# Pung

[简体中文](../README.md) · **繁體中文** · [English](../guide/en.md) · [Français](../guide/fr.md) · [Español](../guide/es.md) · [Tiếng Việt](../guide/vi.md) · [Bahasa Indonesia](../guide/id.md) · [ภาษาไทย](../guide/th.md)

<p align="center"><img width="760" src="../docs/assets/voice-to-page.jpg" alt="開口說，文字就出現在游標所在的位置"></p>

## 開口說，文字就出現在游標所在的位置

Pung 把你說的話整理成可以編輯的文字。語音辨識和文字整理要用哪個服務，都由你決定。

**[設定指南 ↗](https://iameteor.github.io/Pung/zh-Hant.html#setup)** · [介面預覽](https://iameteor.github.io/Pung/zh-Hant.html#features) · [MIT](../LICENSE)

> 各平台的功能有所不同。圖中為開發團隊直接發行的 macOS 版，介面語言為簡體中文。 介面截圖使用示範資料。

### 使用範例

| 你說的話 | 整理後 |
| --- | --- |
| 呃，我們禮拜三開會，喔不對，禮拜四下午三點，記得帶 API 文件。 | 我們禮拜四下午三點開會，記得帶 API 文件。 |

## 在 Mac 上開始使用

### 1. 首次開啟

如果你的 Mac 已安裝 Pung，請開啟 App，並依提示允許使用麥克風。若要在其他 App 使用單鍵聽寫和自動貼上，還需授予「輔助使用」權限。

### 2. 選擇語音辨識服務

在偏好設定中開啟「识别与模型」。使用 macOS 內建的語音辨識不需要金鑰。若選擇阿里雲百鍊即時辨識，請輸入自己的 DashScope API 金鑰，允許傳送錄音後測試連線。

**自訂 ASR** — 自訂 ASR 支援與 OpenAI 相容、無須驗證身分的語音轉文字 API。填入網址和模型名稱後進行試音。透過網際網路連線時，請使用 HTTPS。

### 3. 連接語言模型

開啟「整理与翻译」，選擇服務供應商，再展開「连接设置」。填入模型名稱和自己的 API 金鑰，確認接收方並允許傳送文字與詞庫後，儲存並測試連線。只需要語音轉文字的話，可以略過這一步。

<p align="center"><img width="680" src="../docs/assets/connect.png" alt="兩項服務各要填寫哪些資料？"></p>

### 4. 試著說一句話

<kbd>Ctrl</kbd> → <img src="../docs/assets/listening.png" height="24" alt="聽寫"> → <kbd>Ctrl</kbd>

把游標放在空白輸入欄位，按一下左側的 Control 鍵，說完一句話再按一下，確認文字是否正確。若有其他聽寫 App 使用相同快捷鍵，請先將它關閉。

<p align="center"><img width="680" src="../docs/assets/shortcuts.png" alt="快捷鍵"></p>

## 主要功能

### 聽寫

在 Mac 上按一下左側的 Control 鍵開始聽寫，說完再按一下。Pung 會把整理好的文字貼到輸入欄位。無法自動貼上時，可以手動複製。

<p align="center"><img width="700" src="../docs/assets/result.png" alt="整理後"></p>

### 翻譯

在 Mac 上點一下翻譯按鈕，就能從 16 種目標語言中任選一種。只想翻譯這一次，預設快捷鍵是 Option + Shift + E。

<p align="center"><img width="680" src="../docs/assets/translate.png" alt="翻譯"></p>

<details><summary>輸出語言</summary>

<p align="center"><img width="680" src="../docs/assets/preferences.png" alt="輸出語言"></p>

</details>

### 語音問答

點選「百科问答」即可在主視窗查看回答。用已啟用的問答快捷鍵提問時，回答會出現在浮動視窗。你可以複製回答，Pung 不會自動貼上或搜尋網頁。

<p align="center"><img width="420" src="../docs/assets/ask.png" alt="語音問答"></p>

## 隱私權與資料

只有你主動開始聽寫時，Pung 才會錄音。Pung 會依設定將錄音或文字傳給你選擇的服務，供應商可能收費或保留資料。請勿公開 API 金鑰。正式版處理成功後只保留文字，失敗時會將錄音存在裝置上，方便重試。

## 遇到問題時

如果文字沒有自動貼上，請檢查「輔助使用」權限，並讓原本的視窗保持在最前方。需要從記錄複製時，請先確認輸入欄位中還沒有這段文字，避免重複貼上。

回報問題時，請提供作業系統、Pung 版本和重現步驟。請勿附上金鑰、私人錄音、完整的服務網址或含有個人資料的螢幕截圖。

---

這個儲存庫僅提供產品介紹和使用指南，不包含 Pung 應用程式或原始碼。MIT 授權條款僅適用於公開文件，不涵蓋應用程式。

[简体中文](../README.md) · **繁體中文** · [English](../guide/en.md) · [Français](../guide/fr.md) · [Español](../guide/es.md) · [Tiếng Việt](../guide/vi.md) · [Bahasa Indonesia](../guide/id.md) · [ภาษาไทย](../guide/th.md)
