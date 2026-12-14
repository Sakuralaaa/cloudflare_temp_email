<script setup>
import { computed, nextTick, onMounted, ref, watch } from 'vue'
import { useLocalStorage } from '@vueuse/core'
import { useMessage } from 'naive-ui'
import DOMPurify from 'dompurify'
import {
  ReplyFilled, ForwardFilled, SendRound, CloseRound,
  OpenInNewRound, MoreHorizRound, AttachFileRound
} from '@vicons/material'
import { useGlobalState } from '../store'
import { utcToLocalDate } from '../utils'
import ShadowHtmlComponent from './ShadowHtmlComponent.vue'

const props = defineProps({
  mail: {
    type: Object,
    required: true
  },
  mode: {
    type: String,
    default: 'reply', // 'reply' | 'followup' | 'forward'
  },
  allowEditFrom: {
    type: Boolean,
    default: false,
  },
  fetchLatestSent: {
    type: Function,
    default: null,
  },
  onSend: {
    type: Function,
    required: true,
  },
  onClose: {
    type: Function,
    required: true,
  },
  onOpenFullEditor: {
    type: Function,
    default: null,
  },
})

const message = useMessage()
const { useUTCDate, preferredLocale } = useGlobalState()
const isZh = computed(() => {
  const loc = (preferredLocale.value || navigator.language || '').toLowerCase()
  return loc.startsWith('zh')
})

const fromNameCache = useLocalStorage('inlineReplyFromNameCache', {})

const rootEl = ref(null)
const bodyInputRef = ref(null)
const fileInputRef = ref(null)
const sending = ref(false)
const showQuotedPreview = ref(true)
const includeQuote = ref(true)
const showExtraHeaders = ref(false)
const latestSentMail = ref(null)
const quoteSourceMode = ref('original') // 'original' | 'latestSent'
const attachments = ref([]) // [{ id, filename, content (base64), content_type, size }]

const MAX_ATTACHMENT_COUNT = 5
const MAX_SINGLE_FILE_BYTES = 10 * 1024 * 1024
const MAX_TOTAL_BYTES = 15 * 1024 * 1024

const formatFileSize = (bytes) => {
  if (!bytes || bytes < 1024) return `${bytes || 0} B`
  if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} KB`
  return `${(bytes / (1024 * 1024)).toFixed(2)} MB`
}

const readFileAsBase64 = (file) => new Promise((resolve, reject) => {
  const reader = new FileReader()
  reader.onload = () => {
    const result = String(reader.result || '')
    const commaIdx = result.indexOf(',')
    resolve(commaIdx >= 0 ? result.slice(commaIdx + 1) : result)
  }
  reader.onerror = () => reject(new Error(isZh.value ? '读取文件失败' : 'Failed to read file'))
  reader.readAsDataURL(file)
})

const addFiles = async (fileList) => {
  const files = Array.from(fileList || [])
  if (!files.length) return
  for (const file of files) {
    if (attachments.value.length >= MAX_ATTACHMENT_COUNT) {
      message.warning(isZh.value ? `最多只能添加 ${MAX_ATTACHMENT_COUNT} 个附件` : `Max ${MAX_ATTACHMENT_COUNT} attachments`)
      break
    }
    if (file.size > MAX_SINGLE_FILE_BYTES) {
      message.error(isZh.value ? `「${file.name}」超过 10 MB 限制` : `"${file.name}" exceeds 10 MB limit`)
      continue
    }
    const currentTotal = attachments.value.reduce((acc, a) => acc + (a.size || 0), 0)
    if (currentTotal + file.size > MAX_TOTAL_BYTES) {
      message.error(isZh.value ? '附件总大小不能超过 15 MB' : 'Total attachment size cannot exceed 15 MB')
      break
    }
    try {
      const base64 = await readFileAsBase64(file)
      attachments.value.push({
        id: `${Date.now()}-${Math.random().toString(36).slice(2, 8)}`,
        filename: file.name || `attachment-${attachments.value.length + 1}`,
        content: base64,
        content_type: file.type || 'application/octet-stream',
        size: file.size,
      })
    } catch (err) {
      message.error(err?.message || (isZh.value ? '附件读取失败' : 'Failed to read attachment'))
    }
  }
}

const handleFileChange = async (e) => {
  await addFiles(e?.target?.files)
  if (e?.target) e.target.value = ''
}

const triggerFilePicker = () => {
  fileInputRef.value?.click?.()
}

const removeAttachment = (id) => {
  attachments.value = attachments.value.filter(a => a.id !== id)
}

const handlePaste = async (e) => {
  const items = Array.from(e?.clipboardData?.items || [])
  const pastedFiles = items
    .filter(item => item.kind === 'file')
    .map(item => item.getAsFile())
    .filter(Boolean)
  if (pastedFiles.length > 0) {
    await addFiles(pastedFiles)
  }
}

const fromMail = ref('')
const fromName = ref('')
const toMail = ref('')
const toName = ref('')
const subject = ref('')
const content = ref('')

const parseEmailAddress = (raw) => {
  const str = (raw || '').trim()
  const angleMatch = /^"?([^"<]+?)"?\s*<([^>]+)>$/.exec(str)
  if (angleMatch) {
    return { name: angleMatch[1].trim(), email: angleMatch[2].trim() }
  }
  const emailInStr = /([A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,})/.exec(str)
  if (emailInStr) {
    return { name: '', email: emailInStr[1].trim() }
  }
  return { name: '', email: '' }
}

const parseSender = (mail) => {
  const parsed = parseEmailAddress(mail?.source)
  if (parsed.email) return parsed
  return { name: '', email: (mail?.originalSource || '').trim() }
}

const formatSubject = (rawSubject, mode) => {
  const clean = (rawSubject || '').trim()
  if (mode === 'forward') {
    return /^(fwd?|转发)\s*[:：]/i.test(clean) ? clean : `Fwd: ${clean}`
  }
  return /^(re|回复)\s*[:：]/i.test(clean) ? clean : `Re: ${clean}`
}

const escapeHtml = (str) => String(str ?? '')
  .replaceAll('&', '&amp;')
  .replaceAll('<', '&lt;')
  .replaceAll('>', '&gt;')
  .replaceAll('"', '&quot;')
  .replaceAll("'", '&#39;')

// Active mail object being quoted: either the latest follow-up we sent, or the current mail
const activeQuoteMail = computed(() => {
  if (props.mode === 'reply' && quoteSourceMode.value === 'latestSent' && latestSentMail.value) {
    return latestSentMail.value
  }
  return props.mail
})

const hasHtmlOriginal = computed(() => {
  const m = activeQuoteMail.value
  if (!m) return false
  if (m.is_html === true) return Boolean(m.message || m.content)
  if (m.is_html === false) return false
  const html = m.message || ''
  return Boolean(html && /<[a-z][\s\S]*>/i.test(html))
})

const sanitizedQuotedHtml = computed(() => {
  if (!hasHtmlOriginal.value) return ''
  const rawHtml = activeQuoteMail.value?.message || activeQuoteMail.value?.content || ''
  return DOMPurify.sanitize(rawHtml)
})

const plainOriginalText = computed(() => {
  const m = activeQuoteMail.value
  if (!m) return ''
  const plainCandidate = m.is_html === false ? (m.content || m.text) : m.text
  if (plainCandidate && plainCandidate.trim()) {
    return plainCandidate.replace(/\r\n/g, '\n').replace(/\n{3,}/g, '\n\n').trim()
  }
  const htmlCandidate = m.message || m.content || ''
  if (htmlCandidate) {
    try {
      const div = document.createElement('div')
      div.innerHTML = htmlCandidate
      div.querySelectorAll('script, style').forEach(n => n.remove())
      return (div.textContent || '').replace(/\r\n/g, '\n').replace(/\n{3,}/g, '\n\n').trim()
    } catch {
      return ''
    }
  }
  return ''
})

const quoteHeaderLine = computed(() => {
  const m = activeQuoteMail.value
  const dateStr = utcToLocalDate(m?.created_at, useUTCDate.value)
  const sender = m?.source || m?.originalSource || (m?.from_name ? `${m.from_name} <${m.address}>` : m?.address) || ''
  if (props.mode === 'forward') {
    const toStr = m?.to_mail || m?.address || ''
    return `---------- Forwarded message ----------\nFrom: ${sender}\nDate: ${dateStr}\nSubject: ${m?.subject || ''}\nTo: ${toStr}`
  }
  return `On ${dateStr}, ${sender} wrote:`
})

const formattedQuotedText = computed(() => {
  const orig = plainOriginalText.value
  if (!orig) return ''
  if (props.mode === 'forward') {
    return `${quoteHeaderLine.value}\n\n${orig}`
  }
  const quoted = orig.split('\n').map(line => `> ${line}`).join('\n')
  return `${quoteHeaderLine.value}\n${quoted}`
})

const hasQuotedContent = computed(() => Boolean(sanitizedQuotedHtml.value || formattedQuotedText.value))

let sentLookupToken = 0
const detectLatestSentFollowup = async (fromAddr, toAddr, currentMail) => {
  latestSentMail.value = null
  quoteSourceMode.value = 'original'
  if (props.mode !== 'reply' || !props.fetchLatestSent || !fromAddr || !toAddr) return
  const token = ++sentLookupToken
  try {
    const found = await props.fetchLatestSent(fromAddr, toAddr, currentMail)
    if (token !== sentLookupToken || !found) return
    latestSentMail.value = found
    quoteSourceMode.value = 'latestSent'
    if (found.from_name && !fromName.value.trim()) {
      fromName.value = found.from_name
    }
  } catch {
    // non-fatal: keep quoting original received mail
  }
}

const initFields = () => {
  const m = props.mail
  if (!m) return
  const addr = (m.address || '').trim()
  fromMail.value = addr
  fromName.value = (m.from_name || '').trim() || (addr && fromNameCache.value?.[addr.toLowerCase()]) || ''

  if (props.mode === 'reply') {
    const sender = parseSender(m)
    toMail.value = sender.email
    toName.value = sender.name
  } else if (props.mode === 'followup') {
    const recipient = parseEmailAddress(m.to_email_bare || m.to_mail)
    toMail.value = recipient.email || (m.to_email_bare || '').trim()
    toName.value = (m.to_name_bare || '').trim() || recipient.name
  } else {
    toMail.value = ''
    toName.value = ''
  }

  subject.value = formatSubject(m.subject, props.mode)
  content.value = ''
  attachments.value = []
  includeQuote.value = true
  showQuotedPreview.value = true
  showExtraHeaders.value = false
  detectLatestSentFollowup(fromMail.value, toMail.value, m)
}

watch([() => props.mail?.id, () => props.mode], () => {
  initFields()
  nextTick(() => {
    rootEl.value?.scrollIntoView({ behavior: 'smooth', block: 'nearest' })
    bodyInputRef.value?.focus?.()
  })
}, { immediate: true })

onMounted(() => {
  nextTick(() => {
    rootEl.value?.scrollIntoView({ behavior: 'smooth', block: 'nearest' })
    bodyInputRef.value?.focus?.()
  })
})

const buildFinalPayloadContent = () => {
  const typed = (content.value || '').trimEnd()
  if (includeQuote.value && hasHtmlOriginal.value && sanitizedQuotedHtml.value) {
    const typedHtml = typed
      ? `<div style="font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,sans-serif;font-size:14px;line-height:1.6;">${escapeHtml(typed).replace(/\n/g, '<br>')}</div>`
      : ''
    const headerHtml = `<div style="color:#555;font-size:12px;margin-bottom:8px;">${escapeHtml(quoteHeaderLine.value).replace(/\n/g, '<br>')}</div>`
    const quoteHtml = `<div class="gmail_quote" style="margin-top:16px;">${headerHtml}<blockquote style="margin:0 0 0 0.8ex;border-left:2px solid #ccc;padding-left:1ex;">${sanitizedQuotedHtml.value}</blockquote></div>`
    return {
      isHtml: true,
      content: `${typedHtml}${quoteHtml}`,
    }
  }
  if (!includeQuote.value || !formattedQuotedText.value) {
    return { isHtml: false, content: typed }
  }
  return {
    isHtml: false,
    content: typed ? `${typed}\n\n${formattedQuotedText.value}` : formattedQuotedText.value,
  }
}

const handleSend = async () => {
  if (sending.value) return
  const from = fromMail.value.trim()
  const to = toMail.value.trim()
  const subj = subject.value.trim()
  const finalBody = buildFinalPayloadContent()

  if (props.allowEditFrom && !from) {
    message.error(isZh.value ? '请填写发件邮箱' : 'Please enter sender email')
    return
  }
  if (!to) {
    message.error(isZh.value ? '请填写收件邮箱' : 'Please enter recipient email')
    return
  }
  if (!subj) {
    message.error(isZh.value ? '请填写邮件主题' : 'Please enter subject')
    return
  }
  if (!content.value.trim() && (props.mode === 'reply' || props.mode === 'followup')) {
    message.error(isZh.value ? '请输入回复内容' : 'Please enter your reply')
    return
  }

  const trimmedFromName = fromName.value.trim()
  if (from && trimmedFromName) {
    fromNameCache.value = {
      ...fromNameCache.value,
      [from.toLowerCase()]: trimmedFromName,
    }
  }

  sending.value = true
  try {
    const attachmentPayload = attachments.value.map(a => ({
      filename: a.filename,
      content: a.content,
      content_type: a.content_type,
      size: a.size,
    }))
    await props.onSend({
      from_name: trimmedFromName,
      from_mail: from,
      to_name: toName.value.trim(),
      to_mail: to,
      subject: subj,
      is_html: finalBody.isHtml,
      content: finalBody.content,
      ...(attachmentPayload.length > 0 ? { attachments: attachmentPayload } : {}),
    })
    message.success(isZh.value ? '邮件已发送' : 'Email sent')
    content.value = ''
    attachments.value = []
    props.onClose()
  } catch (err) {
    message.error(err?.message || (isZh.value ? '发送失败' : 'Failed to send'))
  } finally {
    sending.value = false
  }
}

const handleOpenFull = () => {
  if (!props.onOpenFullEditor) return
  const finalBody = buildFinalPayloadContent()
  props.onOpenFullEditor({
    fromName: fromName.value.trim(),
    fromMail: fromMail.value.trim(),
    toName: toName.value.trim(),
    toMail: toMail.value.trim(),
    subject: subject.value.trim(),
    contentType: finalBody.isHtml ? 'html' : 'text',
    content: finalBody.content,
  })
}

const handleKeydown = (e) => {
  if ((e.metaKey || e.ctrlKey) && e.key === 'Enter') {
    e.preventDefault()
    handleSend()
  }
}
</script>

<template>
  <div ref="rootEl" class="inline-reply-card" @keydown="handleKeydown">
    <!-- Top Header Bar -->
    <div class="reply-card-header">
      <div class="reply-mode-badge">
        <n-icon :component="mode === 'forward' ? ForwardFilled : ReplyFilled" :size="16" />
        <span>{{
          mode === 'forward'
            ? (isZh ? '转发邮件' : 'Forward')
            : mode === 'followup'
              ? (isZh ? '继续跟进 / 回复' : 'Follow up')
              : (isZh ? '快捷回复' : 'Reply')
        }}</span>
      </div>
      <div class="reply-header-actions">
        <button
          type="button"
          class="reply-text-btn"
          @click="showExtraHeaders = !showExtraHeaders"
        >
          {{ showExtraHeaders ? (isZh ? '收起发件设置' : 'Hide options') : (isZh ? '发件人/主题' : 'From / Subject') }}
        </button>
        <button
          v-if="onOpenFullEditor"
          type="button"
          class="reply-text-btn"
          @click="handleOpenFull"
          :title="isZh ? '切换到完整发信编辑器（支持富文本/HTML）' : 'Open in full composer'"
        >
          <n-icon :component="OpenInNewRound" :size="14" />
          <span>{{ isZh ? '完整编辑器' : 'Full editor' }}</span>
        </button>
        <button
          type="button"
          class="reply-close-btn"
          @click="onClose"
          :aria-label="isZh ? '关闭回复框' : 'Close'"
        >
          <n-icon :component="CloseRound" :size="16" />
        </button>
      </div>
    </div>

    <!-- Compact Recipient Summary Row (always visible) -->
    <div class="reply-meta-rows">
      <div class="reply-meta-row">
        <span class="meta-label">{{ isZh ? '发往' : 'To' }}</span>
        <n-input
          v-model:value="toMail"
          size="small"
          :placeholder="isZh ? '收件人邮箱地址' : 'Recipient email address'"
          class="meta-input"
        />
      </div>

      <div v-if="!showExtraHeaders" class="reply-meta-summary" @click="showExtraHeaders = true">
        <span>{{ isZh ? '发件邮箱' : 'From' }}: <strong>{{ fromMail || '—' }}</strong><template v-if="fromName"> ({{ fromName }})</template></span>
        <span class="meta-dot">·</span>
        <span class="meta-subj-preview">{{ subject }}</span>
      </div>

      <template v-else>
        <div class="reply-meta-row split-row">
          <div class="reply-meta-field">
            <span class="meta-label">{{ isZh ? '发件邮箱' : 'From' }}</span>
            <n-input
              v-model:value="fromMail"
              size="small"
              :disabled="!allowEditFrom"
              :placeholder="isZh ? '发件邮箱地址' : 'Sender email'"
            />
          </div>
          <div class="reply-meta-field">
            <span class="meta-label">{{ isZh ? '发件昵称' : 'Name' }}</span>
            <n-input
              v-model:value="fromName"
              size="small"
              :placeholder="isZh ? '可选，如 Patryk Stosz' : 'Optional display name'"
            />
          </div>
        </div>
        <div class="reply-meta-row">
          <span class="meta-label">{{ isZh ? '主题' : 'Subject' }}</span>
          <n-input
            v-model:value="subject"
            size="small"
            :placeholder="isZh ? '邮件主题' : 'Subject'"
          />
        </div>
      </template>
    </div>

    <!-- Main Reply Body -->
    <div class="reply-editor-area" @paste="handlePaste">
      <n-input
        ref="bodyInputRef"
        v-model:value="content"
        type="textarea"
        :autosize="{ minRows: 5, maxRows: 14 }"
        :placeholder="mode === 'forward'
          ? (isZh ? '可添加转发附言（支持直接粘贴截图，Ctrl/Cmd + Enter 发送）...' : 'Add a message (paste images or Ctrl/Cmd + Enter to send)...')
          : (isZh ? '直接输入回复内容，支持直接粘贴截图（Ctrl/Cmd + Enter 发送）...' : 'Write your reply here (paste images or Ctrl/Cmd + Enter to send)...')"
        class="reply-textarea"
      />

      <!-- Attached files chips -->
      <div v-if="attachments.length > 0" class="attachment-chips">
        <div v-for="att in attachments" :key="att.id" class="attachment-chip">
          <n-icon :component="AttachFileRound" :size="14" class="att-icon" />
          <span class="att-name" :title="att.filename">{{ att.filename }}</span>
          <span class="att-size">{{ formatFileSize(att.size) }}</span>
          <button
            type="button"
            class="att-remove-btn"
            @click="removeAttachment(att.id)"
            :aria-label="isZh ? '移除附件' : 'Remove attachment'"
          >
            <n-icon :component="CloseRound" :size="13" />
          </button>
        </div>
      </div>

      <!-- Auto-detected prior sent follow-up banner -->
      <div v-if="mode === 'reply' && latestSentMail" class="sent-chain-banner">
        <span>
          {{ quoteSourceMode === 'latestSent'
            ? (isZh
                ? `已自动接续你于 ${utcToLocalDate(latestSentMail.created_at, useUTCDate)} 发给对方的上一封邮件`
                : `Quoting your latest sent email from ${utcToLocalDate(latestSentMail.created_at, useUTCDate)}`)
            : (isZh
                ? `你已于 ${utcToLocalDate(latestSentMail.created_at, useUTCDate)} 发过一封跟进邮件`
                : `You sent a follow-up on ${utcToLocalDate(latestSentMail.created_at, useUTCDate)}`)
          }}
        </span>
        <button
          type="button"
          class="chain-switch-btn"
          @click="quoteSourceMode = quoteSourceMode === 'latestSent' ? 'original' : 'latestSent'"
        >
          {{ quoteSourceMode === 'latestSent'
            ? (isZh ? '改回仅引用对方原信' : 'Quote received mail instead')
            : (isZh ? '切回引用我上一封去信' : 'Quote my last sent mail')
          }}
        </button>
      </div>

      <!-- Gmail-style collapsible quoted context -->
      <div v-if="hasQuotedContent" class="quote-section">
        <div class="quote-controls">
          <button
            type="button"
            class="quote-dots-btn"
            @click="showQuotedPreview = !showQuotedPreview"
            :title="showQuotedPreview ? (isZh ? '折叠引用原文' : 'Hide quoted text') : (isZh ? '展开引用原文' : 'Show quoted text')"
          >
            <n-icon :component="MoreHorizRound" :size="16" />
          </button>
          <n-checkbox v-model:checked="includeQuote" size="small">
            <span class="quote-check-label">{{ isZh ? '发送时附带原文引用' : 'Include quoted message' }}</span>
          </n-checkbox>
        </div>
        <div v-if="showQuotedPreview && includeQuote" class="quote-preview-box">
          <div class="quote-header-line">{{ quoteHeaderLine }}</div>
          <div v-if="hasHtmlOriginal" class="quote-html-body">
            <ShadowHtmlComponent :htmlContent="sanitizedQuotedHtml" />
          </div>
          <pre v-else class="quote-preview">{{ formattedQuotedText }}</pre>
        </div>
      </div>
    </div>

    <!-- Footer Action Bar -->
    <div class="reply-card-footer">
      <div class="reply-footer-left">
        <n-button
          type="primary"
          size="medium"
          :loading="sending"
          @click="handleSend"
        >
          <template #icon><n-icon :component="SendRound" /></template>
          {{ isZh ? '发送' : 'Send' }}
        </n-button>
        <input
          ref="fileInputRef"
          type="file"
          multiple
          accept="image/*,.pdf,.doc,.docx,.xls,.xlsx,.ppt,.pptx,.txt,.csv,.zip"
          class="hidden-file-input"
          @change="handleFileChange"
        />
        <n-button
          size="small"
          secondary
          :disabled="sending || attachments.length >= MAX_ATTACHMENT_COUNT"
          @click="triggerFilePicker"
        >
          <template #icon><n-icon :component="AttachFileRound" /></template>
          {{ isZh ? '添加附件' : 'Attach' }}<template v-if="attachments.length"> ({{ attachments.length }})</template>
        </n-button>
        <span class="shortcut-hint">Ctrl/⌘ + Enter</span>
      </div>
      <n-button quaternary size="small" @click="onClose">
        {{ isZh ? '取消' : 'Discard' }}
      </n-button>
    </div>
  </div>
</template>

<style scoped>
.inline-reply-card {
  margin-top: 18px;
  border-radius: 14px;
  border: 1px solid var(--app-accent-border, var(--app-border-strong));
  background: var(--app-surface);
  box-shadow: 0 6px 24px rgba(15, 23, 42, 0.06);
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.reply-card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 10px 14px;
  background: var(--app-surface-subtle);
  border-bottom: 1px solid var(--app-border);
}

.reply-mode-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  font-weight: 600;
  color: var(--app-accent);
}

.reply-header-actions {
  display: flex;
  align-items: center;
  gap: 6px;
}

.reply-text-btn {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px 8px;
  border: none;
  border-radius: 6px;
  background: transparent;
  color: var(--app-text-secondary);
  font-size: 12px;
  cursor: pointer;
  transition: background 0.15s, color 0.15s;
}

.reply-text-btn:hover {
  background: var(--app-surface-hover);
  color: var(--app-text);
}

.reply-close-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 26px;
  border: none;
  border-radius: 6px;
  background: transparent;
  color: var(--app-text-secondary);
  cursor: pointer;
}

.reply-close-btn:hover {
  background: var(--app-surface-hover);
  color: var(--app-text);
}

.reply-meta-rows {
  padding: 10px 14px 6px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  border-bottom: 1px solid var(--app-border);
}

.reply-meta-row {
  display: flex;
  align-items: center;
  gap: 8px;
}

.reply-meta-row.split-row {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 10px;
}

.reply-meta-field {
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
}

.meta-label {
  font-size: 12px;
  color: var(--app-text-tertiary);
  white-space: nowrap;
  min-width: 48px;
}

.reply-meta-summary {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
  font-size: 12px;
  color: var(--app-text-secondary);
  padding: 2px 0 4px;
  cursor: pointer;
}

.reply-meta-summary:hover {
  color: var(--app-text);
}

.meta-dot {
  color: var(--app-text-tertiary);
}

.meta-subj-preview {
  color: var(--app-text-tertiary);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 420px;
}

.reply-editor-area {
  padding: 12px 14px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.reply-textarea :deep(textarea) {
  font-size: 14px;
  line-height: 1.6;
}

.sent-chain-banner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
  padding: 7px 11px;
  border-radius: 8px;
  background: var(--app-accent-soft);
  border: 1px solid var(--app-accent-border);
  font-size: 12px;
  color: var(--app-text-secondary);
}

.chain-switch-btn {
  border: none;
  background: transparent;
  color: var(--app-accent);
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
  padding: 2px 4px;
  border-radius: 4px;
}

.chain-switch-btn:hover {
  text-decoration: underline;
}

.quote-section {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.quote-controls {
  display: flex;
  align-items: center;
  gap: 10px;
}

.quote-dots-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 20px;
  border-radius: 6px;
  border: 1px solid var(--app-border);
  background: var(--app-surface-subtle);
  color: var(--app-text-secondary);
  cursor: pointer;
}

.quote-dots-btn:hover {
  background: var(--app-surface-hover);
  color: var(--app-text);
}

.quote-check-label {
  font-size: 12px;
  color: var(--app-text-secondary);
}

.quote-preview-box {
  padding: 10px 12px;
  border-left: 3px solid var(--app-border-strong);
  background: var(--app-surface-subtle);
  border-radius: 0 8px 8px 0;
  max-height: 240px;
  overflow-y: auto;
  overflow-x: hidden;
}

.quote-header-line {
  font-size: 12px;
  color: var(--app-text-tertiary);
  white-space: pre-wrap;
  margin-bottom: 8px;
}

.quote-html-body {
  background: #ffffff;
  border-radius: 6px;
  padding: 8px 10px;
  border: 1px solid var(--app-border);
  overflow-x: auto;
}

.quote-preview {
  margin: 0;
  font-family: inherit;
  font-size: 12px;
  line-height: 1.55;
  color: var(--app-text-secondary);
  white-space: pre-wrap;
  word-break: break-word;
}

.hidden-file-input {
  display: none;
}

.attachment-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.attachment-chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  max-width: 100%;
  padding: 4px 8px 4px 9px;
  border-radius: 8px;
  border: 1px solid var(--app-border-strong);
  background: var(--app-surface-subtle);
  font-size: 12px;
  color: var(--app-text);
}

.att-icon {
  color: var(--app-accent);
  flex-shrink: 0;
}

.att-name {
  max-width: 220px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-weight: 500;
}

.att-size {
  color: var(--app-text-tertiary);
  font-size: 11px;
  flex-shrink: 0;
}

.att-remove-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 18px;
  height: 18px;
  border: none;
  border-radius: 50%;
  background: transparent;
  color: var(--app-text-secondary);
  cursor: pointer;
  padding: 0;
}

.att-remove-btn:hover {
  background: var(--app-surface-hover);
  color: var(--app-text);
}

.reply-card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 14px;
  border-top: 1px solid var(--app-border);
  background: var(--app-surface-subtle);
}

.reply-footer-left {
  display: flex;
  align-items: center;
  gap: 10px;
}

.shortcut-hint {
  font-size: 11.5px;
  color: var(--app-text-tertiary);
}

@media (max-width: 640px) {
  .reply-meta-row.split-row {
    grid-template-columns: 1fr;
  }
  .shortcut-hint {
    display: none;
  }
  .meta-subj-preview {
    max-width: 100%;
  }
}
</style>
