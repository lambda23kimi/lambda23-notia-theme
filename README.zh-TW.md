# Lambda23 Notia

*Notia，讀作 NOH-tee-a，取希臘語 nótia「南風」之意：溫暖在場，卻從不擋路。致敬 Notion 的視覺語言，與 Notion Labs, Inc. 無隸屬關係。*

[简体中文](README.md) · [English](README.en.md) · **繁體中文** · [日本語](README.ja.md) · [Español](README.es.md)

> **兩件套的一半。** 這是 Lambda23 Notia 的主題，[配套外掛](https://community.obsidian.md/plugins/lambda-notia)補上封面、頁面圖示、屬性 pill 和自動隱藏的介面欄。兩半各自能用，裝齊才是完整的 Notia。
>
> 主題和外掛共用一個版本號，目前配套版本 0.6.0，建議一起更新。

![Notia：Bases 表格被重塑成資料庫頁面，status、priority 與標籤都是彩色 pill](screenshots/main.png)

> 上圖是 Notia 下的 Bases 表格檢視——原生 Bases 換上新裝，讀起來像一頁資料庫。主題單獨的功能見下文列表。

我想讓自己的庫像一頁紙，而不是駕駛艙。Notia 就是我為此做的主題：
乾淨的中性灰側欄與白卡標籤頁、置中的 708px 欄寬、安靜的懸停態，資料庫表格和看板讀起來像頁面。
它致敬 Notion 的視覺語言，與 Notion Labs, Inc. 無關聯。

我的原則：盡可能原生、優雅、基本無感，絕不擋路。Notia 是純 CSS，
沒有素材、不用下載字體、不依賴設定外掛。裝上就是零配置的預設體驗。

![演示](screenshots/demo.gif)

## 外掛亮點功能

主題只能上色，所以這兩個功能在配套外掛
[Lambda23 Notia](https://community.obsidian.md/plugins/lambda-notia) 裡——
需要另外安裝，主題單獨用也完全沒問題。把它們放前面，是因為大家最常問的
就是這兩個。

### ✨ 讓 Jev 幫你挑 emoji

![圖示選擇器裡「智慧推薦」給出的 emoji 候選](screenshots/listing/listing-auto-emoji.png)

挑圖示這種小事我老是拖著，於是讓 Jev 來挑。Jev 是 System One 的快速決策模型，外掛預設就按它調。打開頁面圖示，點
**智慧推薦**，它會讀這篇筆記——讀多少你說了算——從我精選的約 250 個
emoji 裡給出一個排好序的短名單。點一個、按套用，就完了。如果回傳的候選
更多，「換一批」可以翻頁看，不用再發一次請求。

- **預設關閉，接口自備**：填自己的服務位址（System One，或任何 OpenAI 相容的聊天接口，本機模型服務也行）、模型名和 API Key。接口怎麼收費是你和服務商之間的事。
- **Key 存哪裡**：Obsidian 1.11.4 以上存在鑰匙圈裡；更舊的版本沒有鑰匙圈，Key 會存在外掛的資料檔裡，設定頁會明確提醒你。
- **位址格式**：遠端接口必須用 https，http 只允許連本機服務（localhost / 127.0.0.1）。OpenAI 相容接口請填以 `/v1` 結尾的 Base URL（我會拼上 `/chat/completions`），或直接填完整的 `…/chat/completions` 位址；只填網域的話我會拼 `/v1/chat/completions`，路徑不符合這兩種形狀的服務商用不了。
- **傳送前先確認**：不點按鈕什麼都不會傳；第一次點會先顯示將要傳送的範圍和目標位址，確認了才傳，改了傳送範圍或位址會重新問。
- **範圍三檔**：標題和屬性；再加上大綱和正文前 800 字（預設）；或正文最多 8000 字。看起來敏感的屬性（金鑰、token、密碼之類）永遠不傳。
- **不開也能用**：就算你永遠不開它，選擇器本身也是完整的系統 emoji 集，有分類、搜尋（英文名，常用集還帶中文關鍵字）和隨機按鈕。

### 🎨 生成你想要的封面

![封面選擇器：庫內圖片與自動生成封面](screenshots/listing/listing-custom-cover.png)

我不想維護一個會同步、會過期的封面圖資料夾，所以封面可以現生成。選擇器分兩邊：一邊是「庫內的圖片」，庫裡已有的圖片都能瀏覽、搜尋，直接選一張；另一邊是「自動生成」：純色、漸變、2–3 色混色、生成圖案四類，一共 35 種風格、12 套配色。預覽就是頁面上 5:1 橫幅的樣子，不用猜裁切；預覽裡可以直接拖曳調整圖案位置。想碰運氣有兩種隨機：「隨機一個」跨類抽，「同類型換一個」只在目前這一類裡換。

存下來的只是 frontmatter 裡的一行——
`cover: "notia-cover:style=hills;palette=warm"`——每次打開頁面，
外掛在本機把它重新渲染成 SVG。沒有圖片檔、不聯網、離線可用；同一行
永遠同一張圖，同步時就是一行普通文字。有一點先說清：只有這個外掛認識這
一行，沒有外掛時封面就不會顯示——筆記本身不受任何影響。

## 你會得到什麼

- 編輯態與閱讀態一致：字階、清單、待辦、引用、標註、程式碼、表格、屬性、嵌入、Canvas。
- 屬性一眼可分：tags 帶 `#`，aliases 是虛線描邊，列表值有色，連結像連結。
- Bases 像資料庫：42px 行高、看板列、畫廊卡片——騎原生 Bases。
- 明暗結構一致，桌面與行動同等用心。中文優先 PingFang。
- 懸浮的側邊欄與圖示欄收成一張安靜的卡片，貼著視窗邊緣，不搶地方。
- Markdown 永遠是純 Markdown，不綁架你的筆記。

## 配套外掛

封面與圖示、屬性語義色、可拖曳的區塊把手（桌面端拖動整塊，行動端用選單上移/下移）、斜線選單、懸浮喚出
的隱藏欄這些主題做不到的，在配套外掛 [Lambda23 Notia](https://community.obsidian.md/plugins/lambda-notia) ([GitHub](https://github.com/lambda23kimi/lambda23-notia))。
主題與外掛分別安裝、各自獨立可用，合在一起零第三方依賴。

```yaml
---
cover: "notia-cover:style=hills;palette=warm"
icon: 🚀
status: In progress
priority: High
---
```

封面就是 frontmatter 裡的一行，解除安裝無害。效能（5002 篇庫、交替順序兩輪中位）：主題+外掛開啟 4200 行長文 69ms、僅主題 49ms、預設 64ms；打字與捲動無可測差異。

## 安裝

設定 → 外觀 → 主題 → 管理 → 搜尋 **Lambda23 Notia**。需要 Obsidian 1.9+。

問題與想法歡迎到 GitHub Discussions。GPL-3.0。
