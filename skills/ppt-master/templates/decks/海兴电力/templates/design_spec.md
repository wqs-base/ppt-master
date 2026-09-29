---
deck_id: 海兴电力
kind: deck
category: brand
summary: 海兴电力内部汇报与成果展示，用于应届生试用期中期汇报、部门阶段总结与项目进展汇报，帮助受众快速掌握目标、进度、成果与后续计划；采用深蓝加绿色的企业视觉。
keywords: [海兴电力, 内部汇报, 试用期汇报, 阶段总结, 企业模板]
primary_color: "#002060"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: fidelity
native_structure_mode: structured
page_count: 8
placeholders:
  01_cover: ["{{TITLE}}", "{{SUBTITLE}}", "{{PRESENTER_INFO}}", "{{CONTACT_INFO}}", "{{STOCK_CODE}}"]
  02_toc: ["{{PAGE_TITLE}}", "{{TOC_ITEM_1_TITLE}}", "{{TOC_ITEM_1_DESC}}", "{{TOC_ITEM_2_TITLE}}", "{{TOC_ITEM_2_DESC}}", "{{TOC_ITEM_3_TITLE}}", "{{TOC_ITEM_3_DESC}}", "{{TOC_ITEM_4_TITLE}}", "{{TOC_ITEM_4_DESC}}", "{{TOC_ITEM_5_TITLE}}", "{{TOC_ITEM_5_DESC}}", "{{PAGE_NUM}}"]
  03_chapter: ["{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}", "{{CHAPTER_NUM}}", "{{PAGE_NUM}}"]
  04_content: ["{{PAGE_TITLE}}", "{{SUBTITLE}}", "{{CONTENT_AREA}}", "{{PAGE_NUM}}"]
  04a_content_two_col: ["{{PAGE_TITLE}}", "{{SUBTITLE}}", "{{CONTENT_AREA}}", "{{CONTENT_AREA_RIGHT}}", "{{PAGE_NUM}}"]
  04b_content_cards: ["{{PAGE_TITLE}}", "{{SUBTITLE}}", "{{CARD_1_TITLE}}", "{{CARD_1_BODY}}", "{{CARD_2_TITLE}}", "{{CARD_2_BODY}}", "{{CARD_3_TITLE}}", "{{CARD_3_BODY}}", "{{PAGE_NUM}}"]
  04c_content_gallery: ["{{PAGE_TITLE}}", "{{SUBTITLE}}", "{{GALLERY_IMAGE_1}}", "{{GALLERY_IMAGE_2}}", "{{GALLERY_IMAGE_3}}", "{{GALLERY_IMAGE_4}}", "{{GALLERY_IMAGE_5}}", "{{GALLERY_IMAGE_6}}", "{{GALLERY_CAPTION_1}}", "{{GALLERY_CAPTION_2}}", "{{GALLERY_CAPTION_3}}", "{{GALLERY_CAPTION_4}}", "{{GALLERY_CAPTION_5}}", "{{GALLERY_CAPTION_6}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}", "{{STOCK_CODE}}"]
---

# 海兴电力 — Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | 内部周期性汇报：试用期与转正汇报、季度/年度工作汇报、项目进展与阶段成果汇报、部门交流 |
| Intended audiences and outcomes | 面向直属主管、部门负责人与协同部门；让受众在一次讲解内看清目标、完成进度、关键交付、问题与后续计划，并据此给出评价或决策 |
| Delivery and reading assumptions | 以现场讲解为主，同时允许会后独立阅读；页面需保留可被快速扫描的结论与数据位 |
| Representative narrative/page roles | 当前原型覆盖封面、目录、章节页、开放正文、两栏正文、编号卡片、图片展示与结束语；具体选页、顺序与重复由当前项目的 Strategist 决定 |

- 视觉以深蓝（HEXING navy）与品牌绿（HEXING green）构成的双色企业语言为核心，正文页为白底、标题带浅蓝高亮条，深色页用于封面、章节与封底。
- 结构上分为两个可复用 Master 家族：HEXING Image 承载影像式深色页（封面、封底），HEXING Light 承载白底内容页（目录、章节、正文变体）。两者按明暗影像体系分工，不是按单页拆分的重复 Master。
- 标题统一使用蓝到绿的横向渐变字，正文页右上角固定企业标识、右下角固定页码，页脚统一一条细灰分隔线。

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| HEXING navy | #002060 | 深色页底衬、正文主标题与重点文字、页脚联系信息 |
| HEXING blue | #0D66AA | 标题渐变起点、目录编号块、章节色带起点、两栏强调条 |
| HEXING green | #41B382 | 标题渐变终点、章节色带终点、强调条 |
| Pale blue | #CDE8FF | 标题下方高亮条 |
| Deep blue | #1F4E79 | 封面信息胶囊描边、章节色带起点 |
| Accent orange | #ED7D31 | 少量强调（默认不在原型中使用，供项目按需调用） |
| Text grey | #595959 | 副标题、说明文字、页码 |
| Panel fill / border | #F7FAFD / #D9E6F2 | 正文承载面板与图片占位框 |
| Scrim green | #00B050 | 封面与封底影像蒙版起始色 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Chinese title and body | `Microsoft YaHei, PingFang SC, Arial, sans-serif` | 各级标题、正文、目录项、页脚 |
| Latin numeral and folio | `Arial, sans-serif` | 目录编号、章节号、页码 |

字重仅使用 `bold` 与非粗体两档；标题字号 48–72，副标题 24，正文 16–18，页码 14。字体栈只使用常见系统字体，Windows 优先微软雅黑，macOS 回退苹方，不依赖额外字体安装；原稿中的 OPPOSans 与阿里巴巴普惠体仅作为历史参考，不写入本模板。

## IV. Signature Design Elements

- 页眉系统：正文页右上角固定企业标识（`logo-horizontal.png`），标题左对齐并带 48px 字号与浅蓝高亮条，副标题紧随其下。
- 标题渐变：所有页面标题使用同一条横向线性渐变（#0D66AA → #41B382）；封面与封底标题改为纯白以适配影像底。
- 页脚系统：正文页在 y=663.5 处固定一条 #595959 细线，右下角为页码槽；封面与封底改为白色页脚带，承载地址、网址、电话与股票代码胶囊。
- 影像页：封面与封底使用全幅照片加蓝绿渐变蒙版（#00B050 → #0451A2 → #002060），企业标识置于白色圆角底片之上以保证可读性。
- 承载面板：正文页使用 #F7FAFD 填充、#D9E6F2 描边、12px 圆角的轻面板；两栏页在左右面板左侧各加一条 6px 品牌色强调条（左蓝右绿）。
- 版式节奏：内容区统一位于 y=180–636，左右外边距 61px；目录页使用 5 列等宽栏（栏宽 212，间距 24）。
- 对齐约定（模板级例外）：封面信息胶囊、股票代码胶囊、目录/章节编号与结束语属于短焦点内容，允许在各自 bounds 内居中；其余文本槽一律左上对齐并沿框内换行。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | HEXING Image | cover | Cover | 全幅照片加深蓝绿蒙版，左对齐白色主标题与英文副标题，左下白色信息胶囊，底部白色页脚带 | 主标题、副标题、汇报人信息、页脚联系信息、股票代码 |
| `02_toc.svg` | HEXING Light | toc | Agenda | 顶部深蓝到品牌绿渐变页眉带，居中「目录」标题，下方五列编号导航 | 页面标题、五组目录项标题与说明、页码 |
| `03_chapter.svg` | HEXING Light | chapter | Section Header | 白底左上渐变大标题与浅蓝高亮条，右侧竖向品牌渐变章节号色带 | 章节标题、章节说明、章节编号、页码 |
| `04_content.svg` | HEXING Light | content | Title and Content | 白底标准正文页，单块开放承载面板 | 页面标题、副标题、内容对象、页码 |
| `04a_content_two_col.svg` | HEXING Light | content_two_col | Two Column Content | 左右两栏承载面板，左侧蓝色强调条、右侧绿色强调条 | 页面标题、副标题、左栏内容、右栏内容、页码 |
| `04b_content_cards.svg` | HEXING Light | content_cards | Numbered Cards | 三张等宽编号卡片，圆形编号徽标 | 页面标题、副标题、三组卡片标题与正文、页码 |
| `04c_content_gallery.svg` | HEXING Light | content_gallery | Image Gallery | 三列两行图片框，每框下方图注 | 页面标题、副标题、六个图片对象与六条图注、页码 |
| `05_ending.svg` | HEXING Image | ending | Closing | 全幅照片加深蓝绿蒙版，居中英文结束语与中文标语，底部白色页脚带 | 结束语、收尾标语、页脚联系信息、股票代码 |

## VI. Assets

| File | Intended usage |
| --- | --- |
| `logo-horizontal.png` | 封面/封底左上角标识与全部正文页右上角页眉标识 |
| `cover-photo.jpg` | 封面全幅底图（模板自有影像，可按项目替换） |
| `closing-photo.jpg` | 封底全幅底图（模板自有影像，可按项目替换） |

## VII. Placeholder Overrides

- 封面与封底在规范占位符之外扩展 `{{PRESENTER_INFO}}`、`{{CONTACT_INFO}}`、`{{STOCK_CODE}}`、`{{CLOSING_MESSAGE}}`，用于承载企业页脚与汇报人信息。
- 编号卡片页使用 `{{CARD_N_TITLE}}` / `{{CARD_N_BODY}}`，图片展示页使用 `{{GALLERY_IMAGE_N}}` / `{{GALLERY_CAPTION_N}}`；除目录项的索引式命名外，其余扩展名均为单页族，不跨页复用。
