# Lambda23 Notia

*Notia，读作 NOH-tee-a，取希腊语 nótia「南风」之意：温暖在场，却从不挡路。致敬 Notion 的视觉语言，与 Notion Labs, Inc. 无隶属关系。*

**简体中文** · [English](README.en.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Español](README.es.md)

> **两件套的一半。** 这是 Lambda23 Notia 的主题，[配套插件](https://community.obsidian.md/plugins/lambda-notia)补上封面、页面图标、属性 pill 和自动隐藏的界面栏。两半各自能用，装齐才是完整的 Notia。
>
> 主题和插件共用一个版本号，当前配套版本 0.8.0，建议一起更新。

![Notia：Bases 表格被重塑成数据库页面，status、priority 与标签都是彩色 pill](screenshots/main.png)

> 上图是 Notia 下的 Bases 表格视图——原生 Bases 换上新装，读起来像一页数据库。主题单独的功能见下文列表。

我想让自己的库像一页纸，而不是驾驶舱。Notia 就是我为此做的主题：
干净的中性灰侧栏与白卡标签页、居中的 708px 栏宽、安静的悬停态，数据库表格和看板读起来像页面，
不像电子表格。它致敬 Notion 的视觉语言，与 Notion Labs, Inc. 无关联。

我做所有东西的原则：尽可能原生、优雅、基本无感，绝不挡路。Notia 是
纯 CSS，没有素材、不用下载字体、不依赖设置插件。装上就是我每天在用的
默认体验，零配置。

![演示](screenshots/demo.gif)

## 插件亮点功能

主题只能上色，所以这两个功能在配套插件
[Lambda23 Notia](https://community.obsidian.md/plugins/lambda-notia) 里——
需要另外安装，主题单独用也完全没问题。把它们放前面，是因为大家最常问的
就是这两个。

### ✨ 让 Jev 帮你挑 emoji

![图标选择器里「智能推荐」给出的 emoji 候选](screenshots/listing/listing-auto-emoji.png)

挑图标这种小事我老是拖着，于是让 Jev 来挑。Jev 是 System One 的快速决策模型，插件默认就按它调。打开页面图标，点
**智能推荐**，它会读这篇笔记——读多少你说了算——从我精选的约 250 个
emoji 里给出一个排好序的短名单。点一个、按应用，就完了。如果返回的候选
更多，「换一批」可以翻页看，不用再发一次请求。

- **默认关闭，接口自备**：填自己的服务地址（System One，或任何 OpenAI 兼容的聊天接口，本地模型服务也行）、模型名和 API Key。接口怎么收费是你和服务商之间的事。
- **Key 存哪里**：Obsidian 1.11.4 及以上存在钥匙串里；更旧的版本没有钥匙串，Key 会存在插件的数据文件里，设置页会明确提醒你。
- **地址格式**：远程接口必须用 https，http 只允许连本地服务（localhost / 127.0.0.1）。OpenAI 兼容接口请填以 `/v1` 结尾的 Base URL（我会拼上 `/chat/completions`），或直接填完整的 `…/chat/completions` 地址；只填域名的话我会拼 `/v1/chat/completions`，路径不符合这两种形状的服务商用不了。
- **发送前先确认**：不点按钮什么都不会发；第一次点会先显示将要发送的范围和目标地址，确认了才发，改了发送范围或地址会重新问。
- **范围三档**：标题和属性；再加上大纲和正文前 800 字（默认）；或正文最多 8000 字。看起来敏感的属性（密钥、token、密码之类）永远不发。
- **不开也能用**：就算你永远不开它，选择器本身也是完整的系统 emoji 集，有分类、搜索（英文名，常用集还带中文关键词）和随机按钮。

### 🎨 生成你想要的封面

![封面选择器：库内图片与自动生成封面](screenshots/listing/listing-custom-cover.png)

我不想维护一个会同步、会过期的封面图文件夹，所以封面可以现生成。选择器分两边：一边是「库内的图片」，库里已有的图片都能浏览、搜索，直接选一张；另一边是「自动生成」：纯色、渐变、2–3 色混色、生成图案四类，一共 35 种风格、12 套配色。预览就是页面上 5:1 横幅的样子，不用猜裁切；预览里可以直接拖动调整图案位置。想碰运气有两种随机：「随机一个」跨类抽，「同类型换一个」只在当前这一类里换。

存下来的只是 frontmatter 里的一行——
`cover: "notia-cover:style=hills;palette=warm"`——每次打开页面，
插件在本地把它重新渲染成 SVG。没有图片文件、不联网、离线可用；同一行
永远同一张图，同步时就是一行普通文本。有一点先说清：只有这个插件认识这
一行，没有插件时封面就不会显示——笔记本身不受任何影响。

## 你会得到什么

- 编辑态与阅读态一致：字阶、列表、待办、引用、标注、代码、表格、属性、
  嵌入、Canvas 全覆盖。
- 属性一眼可分：tags 带 `#`，aliases 是虚线描边，列表值有色，链接像链接。
- Bases 像数据库：42px 行高、看板列、画廊卡片——骑原生 Bases，
  不自建数据库。
- 明暗结构一致，桌面移动同等用心。中文优先 PingFang。
- 悬浮的侧边栏与功能区收成一张安静的卡片，贴着窗口边缘，不抢地方。
- Markdown 永远是纯 Markdown，不绑架你的笔记。

## 配套插件

主题只能上色。页面封面与图标、属性语义色、可拖拽的块手柄（桌面端拖动整块，移动端用菜单上移/下移）、
块斜杠菜单（支持中文别名）、悬浮唤出的隐藏栏这些主题做不到的，我做了配套插件
[Lambda23 Notia](https://community.obsidian.md/plugins/lambda-notia) ([GitHub](https://github.com/lambda23kimi/lambda23-notia))。
主题与插件分别安装、各自独立可用；合在一起是一个零第三方依赖的体验。
所有开关都在插件设置里，跟随 App 语言。

```yaml
---
cover: "notia-cover:style=hills;palette=warm"
icon: 🚀
status: In progress
priority: High
---
```

封面就是 frontmatter 里的一行，卸载无害。性能（5002 篇库、交替顺序两轮中位）：主题+插件打开 4200 行长文 69ms、仅主题 49ms、默认 64ms；打字与滚动无可测差异。

## 安装 · Installation

设置 → 外观 → 主题 → 管理 → 搜索 **Lambda23 Notia** → 安装并使用。
需要 Obsidian 1.9+（Bases 需要）。

问题与想法欢迎到 GitHub Discussions。GPL-3.0。
