# SCtA-0007 目录

《Under Mount Saint Elias: The History and Culture of the Yakutat Tlingit》
Frederica de Laguna · Smithsonian Contributions to Anthropology, Volume 7 (1972)

三部全译：第一部由 `SCtA-0007.1-Lo_res.pdf` 转换，第二、三部由 `SCtA-0007.2.epub`、`SCtA-0007.3.epub` 解析。中文译文合计约 119 万字。

## 在线阅读（GitHub Pages）

**https://anarchy0316.github.io/saint-elias-archive/** — 首页即「内容索引」，可切换「全书目录」，并跳转到中英全书对应段落。

- 中文全书：https://anarchy0316.github.io/saint-elias-archive/book/full-text.html
- 英文全书：https://anarchy0316.github.io/saint-elias-archive/book/full-text-en.html
- 手机端：阅读页右下角「☰」打开抽屉目录，「←」返回索引；索引页单列卡片、大按钮，输入框不会触发 iOS 自动缩放。

## 从这里开始

- **[book/full-text.html](book/full-text.html)** — 三部合一的阅读版。带侧边栏目录、原生段落锚点、538 张插图，可直接用浏览器打开阅读。
- **[book/full-text-en.html](book/full-text-en.html)** — 英文全书（三部），与中文版同结构，供中英对照／查证原文。
- **[内容索引.html](内容索引.html)** — 顶部两个标签页：
  - **内容索引**：246 条叙事 / 世界构建素材，按主题与部次筛选；每条有「中文原文」「English」两个按钮，分别跳到中／英全书的对应段落。
  - **全书目录**：三部 43 章 527 节的总目录，按部 → 章 → 节展开，每行都有「中文」「EN」可直接跳到对应位置。
- **[圣伊莱亚斯山下_全书.zip](https://github.com/anarchy0316/saint-elias-archive/releases/download/v1.0/saint-elias-complete.zip)** — 索引 + 中英两本全书 + 全部插图打包（78 MB，因体积超过 GitHub Blob 接口上限，作为 Release 附件提供），可单独发给别人（解压后保持 `book/` 与 `images/` 的相对位置）。

## 目录结构

```
SCtA-0007/
├── book/
│   ├── full-text.html              三部合一阅读版（中文）
│   ├── full-text-en.html           三部合一阅读版（英文）
│   └── images/                     538 张插图（两份 HTML 共用）
├── 内容索引.html                   素材索引（跳转到全书锚点）
├── 圣伊莱亚斯山下_全书.zip          上面两者的打包
├── 中文全本.md / 英文全本.md        第一部中英文合并版（纯 md，供检索/引用）
├── TRANSLATION_GLOSSARY.md          翻译专有词汇表（地名/氏族/人名/术语）
├── md/  md_zh/                      第一部 12 章分章文件
├── source/part2, part3/             第二、三部解析产物（md / md_zh / images）
├── _translate/  _translate23/       翻译中间产物（分块原文与译文、清单、规则）
└── images/                          第一部插图原图
```

## 三部内容

| 部 | 主题 | 文件 |
|---|---|---|
| 第一部 | 土地与人民、家园与领地、18 世纪接触史、神话与历史、房屋、旅行贸易、谋生、社会制度、生命历程 | `md_zh/00_front`–`10_life` |
| 第二部 | 娱乐与艺术、战争与和平、**夸富宴**、治疗与药物、**萨满教**、萨满故事、巫师与陆獭人、人与自然的力量、**神话与故事** | `source/part2/md_zh/` |
| 第三部 | 氏族夸富宴歌曲、仪式歌、儿童歌、萨满之歌、海达口技、图版说明、索引 | `source/part3/md_zh/` |

## 说明

> **注意**：`内容索引.html` 必须和 `book/` 文件夹放在同一层目录里，跳转才有效。如果曾经解压过旧版压缩包（路径里带 `圣伊莱亚斯山下_全书/书/`），那个副本已失效，请删掉并用当前目录或新压缩包。

- 锚点：第一部按 PDF 物理页 `pdf-pN`（N 为 PDF 页码，与原书印刷页码不同）；中文第二、三部按段落 `p2-章节-pN`；英文第二、三部按翻译块 `p2-章节-cK`（每块约 5000 字符，约合 1–2 页），因为英文段落边界无法与中文逐段对齐。
- 索引中标注「第二部另有详述」的条目，完整论述在第二部正文，该条目只依据第一部出现的零散段落。
- 分章文件保留供逐章查阅；插图原图在 `images/`、`source/part2/images/`、`source/part3/images/`。
