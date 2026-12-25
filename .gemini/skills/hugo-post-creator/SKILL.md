---
name: hugo-post-creator
description: 用于在 Hugo 博客中创建符合规范的新文章。当用户要求“写一篇文章”、“新建博客”或“创建 Markdown 文档”时使用。
---

# Hugo 文章创建规范

此 Skill 与 `archetypes/default.md` 保持一致，确保文件名和内容格式严格遵循项目标准。

## 1. 文件存放位置
所有文章必须创建在 `content/posts/` 目录下。

## 2. 文件命名规则
* **推荐**：小写英文或拼音，使用连字符 `-` 分隔单词，避免空格与特殊字符。
  * 示例：`my-first-post.md`、`wo-de-di-yi-pian-wen-zhang.md`
* **允许**：简短中文文件名（与标题一致），URL 会被百分号编码，例如 `挤压.md` → `/posts/%E6%8C%A4%E5%8E%8B/`。已发布文章不要改名，以免破坏外链。

## 3. 内容格式 (Frontmatter)
每篇文章必须以 YAML frontmatter 开头，日期取当前时间：

```markdown
---
title: "文章标题"
date: 'YYYY-MM-DDTHH:mm:ss+08:00'
draft: false
tags: ["标签1", "标签2"]
categories: ["分类"]
toc: true
---

## 文章内容从这里开始...
```

> 历史文章混用 TOML (`+++`) 与 YAML (`---`)，Hugo 均可解析；**新增文章统一使用 YAML**。

## 工作流程
1. **确定标题**：根据用户输入确定文章标题。
2. **生成文件名**：按上述命名规则生成 `content/posts/<文件名>.md`。
3. **填充模板**：使用当前日期与默认配置生成 Frontmatter（`draft: false`）。
4. **撰写内容**：根据主题完成文章主体。
5. **写入文件**：保存到 `content/posts/`，随后可运行 `hugo server -D` 本地预览。
