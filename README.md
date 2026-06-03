# FXF WeChat publishing

FXF 版微信公众号写作与发布 skill。

它把一篇公众号文章拆成一整个可发布工作流：

1. 写 / 润色正文。
2. 生成标题和摘要。
3. 生成公众号封面。
4. 生成正文配图。
5. 转成公众号 HTML。
6. 上传到公众号草稿箱。

## 安装

把仓库克隆到 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/fxfeng1218/fxf-wechat-publishing.git \
  ~/.codex/skills/fxf-wechat-publishing
```

如果已经存在同名目录：

```bash
cd ~/.codex/skills/fxf-wechat-publishing
git pull
```

安装后，在 Codex 里用这些触发语即可调用：

- “写一篇公众号”
- “发公众号”
- “生成公众号封面”
- “发布到草稿箱”
- `/fxf-wechat-publishing`

## 视觉风格

默认使用这次确定的 FXF 视觉版本：

- Retro-tech。
- 90s Macintosh OS user interface。
- Vaporwave / vintage corporate cool。
- 浅茱萸粉 / 裸粉背景。
- 象牙白窗口。
- 1px 黑色边框。
- 1px/2px 直角硬阴影。
- 像素、dither、扫描线质感。
- Codex 紫蓝云图标。

Codex 图标内置在：

```text
assets/codex-color.png
```

## 重点色

Markdown 里的：

```markdown
**重点句**
```

发布时会渲染为紫色粗体：

```text
#7c3aed
```

## 常用命令

```bash
DIR=~/wechat-publish/articles/YYYY-MM-DD-slug

~/.codex/skills/fxf-wechat-publishing/scripts/gen-cover-ai.sh "$DIR" "Codex公众号智能运营系统"
~/.codex/skills/fxf-wechat-publishing/scripts/gen-illustration.sh "$DIR"
~/.codex/skills/fxf-wechat-publishing/scripts/upload-draft.sh "$DIR"
```

## 依赖

- `gpt-image-2-skill`，默认路径：`~/.claude/skills/gpt-image-2-skill`
- Codex 鉴权：`~/.codex/auth.json`
- 公众号 API 凭证：`WECHAT_APPID`、`WECHAT_SECRET`
- 当前公网 IP 已加入公众号后台 IP 白名单

示例：

```bash
export WECHAT_APPID="wx..."
export WECHAT_SECRET="..."
```

发布脚本依赖 `md2wechat` CLI。当前脚本使用的低层命令包括 `upload_image` 和 `create_draft`，请确认你的 `md2wechat` 版本支持这两个命令。

## 输出目录

skill 默认会把文章包放到：

```text
~/wechat-publish/articles/YYYY-MM-DD-{slug}/
```

目录结构大致为：

```text
original.md
article.md
meta.json
cover.png
illustration.png
content.html
draft.json
publish.json
```

## 触发语

- “写一篇公众号”
- “发公众号”
- “生成公众号封面”
- “发布到草稿箱”
- `/fxf-wechat-publishing`
