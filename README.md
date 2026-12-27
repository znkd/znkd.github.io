# 炼金室 🧪

基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 的静态博客，发布于 https://znkd.github.io/ 。

## 环境要求

- Hugo **0.155.2 extended**（与 CI 保持一致，`hugo version` 可查看）
- Git（含子模块支持）

首次克隆后拉取主题子模块：

```bash
git submodule update --init --recursive
```

## 本地开发

```bash
npm run dev        # 等价于 hugo server -D，含草稿，http://localhost:1313
npm run build      # 等价于 hugo --minify，输出到 public/
```

也可以直接执行 `hugo server -D` / `hugo --minify`。`public/` 与 `.hugo_build.lock` 为构建产物，已加入 `.gitignore`，**不要提交**。

## 写新文章

```bash
hugo new posts/my-new-post.md
```

`archetypes/default.md` 会自动生成 YAML frontmatter（`draft: false`），规范见 `.gemini/skills/hugo-post-creator/SKILL.md`：

```yaml
---
title: "文章标题"
date: 'YYYY-MM-DDTHH:mm:ss+08:00'
draft: false
tags: ["标签1"]
categories: ["分类"]
toc: true
---
```

历史文章混用 TOML (`+++`) 与 YAML (`---`)，Hugo 均可解析；**新增文章统一使用 YAML**。已发布文件不要改名，以免破坏外链（中文文件名会被百分号编码，例如 `挤压.md` → `/posts/%E6%8C%A4%E5%8E%8B/`）。

## 阅读数统计

文章页元信息中的阅读数由 [Vercount](https://github.com/EvanNotFound/vercount)（不蒜子兼容实现）提供：

- `layouts/partials/post_meta.html`：覆盖 PaperMod 同名模板，在文章元信息中插入带 `.post-views` 类的 `busuanzi_value_page_pv` span。
- `layouts/partials/extend_head.html`：在列表页（`body.list`）通过 CSS 隐藏 `.post-views`，避免首页出现未回填的占位。
- `layouts/partials/extend_footer.html`：仅文章页加载 `https://events.vercount.one/js`。Vercount 按当前页面 URL 计数，无法在首页列表逐篇显示阅读数。
- `hugo.toml` 的 `params.ShowViews = true` 为总开关；单篇文章可在 frontmatter 设 `ShowViews: false` 关闭。

Vercount 是第三方免费服务（境外接入、无 ICP 备案）。若后续不可用，只需替换 `extend_footer.html` 中的脚本地址为自托管 Vercount 或自建计数 API，span 标识保持兼容即可。

## 关于页定制

关于页使用独立布局，不改动 PaperMod 子模块：

- `content/about/_index.md`：页面文案与结构化数据（`params.tagline`、`params.links`、`params.stack`、`params.site_links`），正文为「简介」段落。
- `layouts/about/list.html`：专属模板（Hero 名片 + 简介 + 技术栈卡片 + 站点信息），遵循语义化标题层级与中文面包屑。
- `assets/css/extended/about.css`：设计 token（明暗双主题，WCAG AA）与组件样式，由 PaperMod 自动打包进 `stylesheet.*.css`，无额外请求。

修改自我介绍、技术栈或链接时，只需编辑 `content/about/_index.md` 的 frontmatter 与正文，无需触碰模板或 CSS。

## 站点图标

站点图标采用与关于页一致的青绿色炼金烧瓶设计（主色 `#0f766e`、亮青 `#5eead4`），存放于 `static/`，路径在 `hugo.toml` 的 `[params.assets]` 中配置：

- `favicon.svg`：矢量主稿（现代浏览器 tab 图标）
- `favicon-16x16.png` / `favicon-32x32.png` / `favicon.ico`：兼容尺寸
- `apple-touch-icon.png`：iOS 主屏幕图标（满铺无透明角，由系统圆角）
- `safari-pinned-tab.svg`：Safari 标签页单色剪影

更换图标时，修改 `favicon.svg` 后按上述尺寸重新导出即可。

## 发布链路

```
master 提交
  └─ .github/workflows/gh-pages.yml
       ├─ pull_request：仅执行 hugo --minify 构建校验
       └─ push：构建后由 peaceiris/actions-gh-pages 推送至 gh-pages 分支
            └─ GitHub Pages（source = gh-pages:/）对外提供服务
```

- 单一发布源为 `gh-pages` 分支；不要恢复 `docs/` 目录或 `publishDir = 'docs'` 配置，以免出现双轨产物。
- 仅 `deploy` job 拥有 `contents: write` 权限，PR 构建为只读，不会覆盖线上内容。
- 自定义域名需同时在仓库设置与 `hugo.toml` 的 `baseURL` 中配置（当前未使用 CNAME）。

## 工具配置

- `.gemini/skills/`：Gemini CLI 技能与文章规范（唯一真源）
- `.windsurf/skills`：指向 `.gemini/skills` 的软链，避免多份副本漂移
