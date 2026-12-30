# Pung

**简体中文** · [繁體中文](guide/zh-Hant.md) · [English](guide/en.md) · [Français](guide/fr.md) · [Español](guide/es.md) · [Tiếng Việt](guide/vi.md) · [Bahasa Indonesia](guide/id.md) · [ภาษาไทย](guide/th.md)

<p align="center"><img width="760" src="docs/assets/voice-to-page.jpg" alt="开口说，落笔在光标处。"></p>

## 开口说，落笔在光标处。

用 Pung 把口述整理成可以直接编辑的文字。语音由谁识别、文字交给哪个模型，都由你选择。

**[设置指南 ↗](https://iameteor.github.io/Pung/index.html#setup)** · [界面预览](https://iameteor.github.io/Pung/index.html#features) · [MIT](LICENSE)

> 本指南以 macOS 直发版中文界面为例。其他平台的功能和快捷键有所不同。 界面截图均使用演示数据。

### 改口也能跟上

| 你说 | 整理后 |
| --- | --- |
| 呃，周三开会……不对，周四下午三点，记得带上 API 文档。 | 周四下午三点开会，记得带上 API 文档。 |

## 在 Mac 上开始

### 1. 首次打开

安装后打开 Pung，允许使用麦克风。要在其他应用里用单键听写和自动粘贴，请在「系统设置 → 隐私与安全性 → 辅助功能」中开启 Pung。

### 2. 选择语音识别

打开「偏好设置 → 识别与模型」。系统语音识别不需要密钥。使用阿里云百炼实时识别时，在上方填入自己的 DashScope API Key，确认录音和词库提示的接收方并测试连接。

**自定义 ASR** — 自建服务可选「自定义 ASR」。目前支持免鉴权的 OpenAI 兼容转写接口，填写地址和模型名，点「试音并启用」。公网请使用 HTTPS。

### 3. 连接文字模型

在下方开启「整理与翻译」，选服务商，展开「连接设置」。核对模型名，填入自己的模型 API Key，确认接收方后允许发送文字与词库，点「保存密钥并测试」。只需转写可跳过。

<p align="center"><img width="680" src="docs/assets/connect.png" alt="两种服务，分别填什么？"></p>

### 4. 试说一句

<kbd>Ctrl</kbd> → <img src="docs/assets/listening.png" height="24" alt="在原处听写"> → <kbd>Ctrl</kbd>

打开一个空白输入框，按左 Ctrl 说一句话，再按一次，核对文字。若其他听写工具也在用左 Ctrl，到「操作与快捷键」换一个键。

<p align="center"><img width="680" src="docs/assets/shortcuts.png" alt="操作与快捷键"></p>

## 使用场景

### 在原处听写

把光标放在输入框，轻按左 Ctrl 开始，说完再按一次。开启自动粘贴后，成稿会填回原处。无法回填时，点浮窗里的「复制」。

<p align="center"><img width="700" src="docs/assets/result.png" alt="整理后"></p>

### 边说边译

在首页点「翻译 · 英文」选择目标语言，支持 16 种。只翻译一次，按 ⌥ Shift E。想回到普通听写，点「智能整理」或「保留原文」。

<p align="center"><img width="680" src="docs/assets/translate.png" alt="边说边译"></p>

<details><summary>输出语言</summary>

<p align="center"><img width="680" src="docs/assets/preferences.png" alt="输出语言"></p>

</details>

### 随口提问

点击「百科问答」，在主窗口查看回答。用已启用的问答快捷键提问，答案会显示在浮窗中。可手动复制，Pung 不会自动粘贴答案或搜索网页。

<p align="center"><img width="420" src="docs/assets/ask.png" alt="随口提问"></p>

## 隐私与数据

录音由你主动开始。音频、文字和授权的词汇按设置发给相应服务，服务商可能收费或留存数据。正式版在本机保留文字，成功后删除录音，失败录音暂存供重试。

## 遇到问题

没有自动输入时，先检查辅助功能权限，并保持原窗口和光标不变。必要时从资料库复制，粘贴前先看是否已有文字，避免重复。

反馈时请说明系统版本、应用版本和复现步骤。请勿提交密钥、私人录音、完整服务地址或含个人内容的截图。

---

此仓库只含产品介绍和使用指南，不提供 Pung 应用或应用源码。MIT 许可仅适用于公开文档，不涵盖应用。

**简体中文** · [繁體中文](guide/zh-Hant.md) · [English](guide/en.md) · [Français](guide/fr.md) · [Español](guide/es.md) · [Tiếng Việt](guide/vi.md) · [Bahasa Indonesia](guide/id.md) · [ภาษาไทย](guide/th.md)
