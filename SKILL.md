---
name: fxf-wechat-publishing
description: 当用户想写、润色、配图或发布微信公众号文章时使用。适合 FXFeng 的公众号运营工作流：从零散想法生成文章包，使用复古 90s Macintosh UI 风格生成封面和正文配图，正文重点文字渲染为紫色，并准备上传到 mp.weixin.qq.com。触发词："公众号"、"写一篇微信文章"、"发公众号"、"草稿箱"、"封面图"、"正文配图"、"/fxf-wechat-publishing"。
---

# FXF WeChat publishing

帮 FXFeng 写并发布微信公众号文章。核心目标不是只输出一段文字，而是产出一整个可发布的文章包：正文、标题、摘要、封面图、正文配图、HTML、草稿数据，并尽量推到公众号草稿箱。

## 风格唯一权威：STYLE.md

写作 / 润色前先读同目录的 [`STYLE.md`](./STYLE.md)，并严格遵循。`SKILL.md` 只管机制和工作流；写作语气、长度、紫色重点、排版红线，以 `STYLE.md` 为准。

## 工作流

### Step 0: 接收输入

输入可以是完整草稿、零散思路、课程信息、语音转写、会议纪要或一个很短的主题。

如果太散，只问一个问题：

> 想写成一篇公众号文章，还是几个独立想法？

### Step 1: 轻润色 / 成稿

- 保留第一人称和口语节奏。
- 修错字、重复字、明显病句。
- 每 1-3 句一段。
- 文章默认 800-1000 字。
- 不加“欢迎关注 / 点赞在看”。
- 不编来源、数据、案例。

### Step 2: 标题候选

给 3 个候选：

- A) 直白型
- B) 场景型
- C) 原文里最有味道的一句

不做标题党。

### Step 3: 摘要

50-80 字，一句话说清读者会获得什么，不复制第一段。

### Step 4: 输出文章包

默认放在：

```text
~/wechat-publish/articles/YYYY-MM-DD-{slug}/
├── original.md
├── article.md
├── meta.json
├── cover.png
├── illustration.png
├── content.html
└── draft.json
```

`meta.json` 至少包含：

```json
{
  "title": "文章标题",
  "summary": "公众号摘要",
  "author": "冯小冯 FXFeng",
  "date": "YYYY-MM-DD",
  "slug": "short-slug"
}
```

### Step 5: 配图

每篇默认两张图：

- `cover.png`：公众号封面，900 x 383，2.35:1。
- `illustration.png`：正文配图，默认竖版 1024 x 1536。

视觉风格固定为 FXF 版：

- 复古科技、90s Macintosh OS user interface。
- 浅茱萸粉 / 裸粉背景，象牙白窗口。
- 1px 纯黑边框，1px/2px 直角硬阴影。
- 低保真像素纹理、dither、扫描线。
- 粗黑复古标题字，正文 UI 字使用等宽 / Monaco / Courier New 气质。
- Codex 图标使用本 skill 内置的 `assets/codex-color.png`。

生成命令：

```bash
~/.codex/skills/fxf-wechat-publishing/scripts/gen-cover-ai.sh <article-folder> ["目标字词"]
~/.codex/skills/fxf-wechat-publishing/scripts/gen-illustration.sh <article-folder>
```

### Step 6: 发布

发布到公众号草稿箱：

```bash
~/.codex/skills/fxf-wechat-publishing/scripts/upload-draft.sh <article-folder>
```

脚本会：

1. 对 `article.md` 跑盘古之白。
2. 上传 `cover.png`。
3. 上传 `illustration.png` 并替换为微信 CDN。
4. 把 Markdown 转成公众号可用 HTML。
5. 把 `**...**` 渲染成紫色粗体。
6. 创建或更新公众号草稿。

前置：

- `WECHAT_APPID`
- `WECHAT_SECRET`
- 当前公网 IP 已加入公众号后台 IP 白名单。

### 完成标准

- 文章目录存在。
- `article.md`、`meta.json`、`cover.png`、`illustration.png` 存在。
- 重点文字是紫色，不是红色。
- 封面一眼能读出主题。
- 正文配图使用复古 UI 风格和 Codex 图标。
- 草稿箱里能看到文章。
