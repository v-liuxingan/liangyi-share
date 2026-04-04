---
title: 使用Claude Code自动发布文章到GitHub Pages完整指南
description: 从仓库初始化到文章发布，每一步都可以通过自然语言指令完成。掌握 Claude Code + GitHub Pages 的自动化写作发布流程。
---

# 使用 Claude Code 自动发布文章到 GitHub Pages 完整指南

## 前言

本文记录了如何让 Claude Code 帮助你撰写文章并自动发布到 GitHub Pages 的完整流程。从仓库初始化到文章发布，每一步都可以通过自然语言指令完成。

---

## 一、整体流程概览

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   撰写文章      │ ──▶ │   Git 提交      │ ──▶ │   GitHub Pages  │
│  (Claude Code)  │     │   (自动推送)    │     │   (自动部署)    │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

**核心步骤：**
1. 创建 GitHub 仓库并配置 GitHub Pages
2. 初始化本地仓库和 Jekyll 配置
3. 让 Claude Code 撰写文章
4. Git 提交并推送到 GitHub
5. GitHub Pages 自动构建和发布

---

## 二、环境准备

### 2.1 前置条件

| 工具 | 用途 | 安装方式 |
|------|------|----------|
| Git | 版本控制 | [git-scm.com](https://git-scm.com/) |
| Claude Code | AI 编程助手 | [claude.ai/code](https://claude.ai/code) |
| GitHub 账号 | 代码托管 | [github.com](https://github.com) |

### 2.2 创建 GitHub 仓库

1. 登录 GitHub，点击 **New repository**
2. 仓库名建议格式：`<username>.github.io` 或自定义名称
3. 选择 **Public**（GitHub Pages 免费版需要公开仓库）
4. 勾选 **Add a README file**
5. 点击 **Create repository**

### 2.3 启用 GitHub Pages

1. 进入仓库 **Settings** → **Pages**
2. Source 选择 **Deploy from a branch**
3. Branch 选择 **main**，目录选择 **/(root)**
4. 点击 **Save**

---

## 三、本地仓库配置

### 3.1 克隆仓库到本地

```bash
git clone https://github.com/<username>/<repo-name>.git
cd <repo-name>
```

### 3.2 创建 Jekyll 配置文件

在仓库根目录创建 `_config.yml`：

```yaml
remote_theme: pages-themes/cayman@v0.2.0
plugins:
- jekyll-remote-theme

title: 你的博客标题
description: 你的博客描述
show_downloads: false

markdown: kramdown
kramdown:
  input: GFM
```

**主题选择：**

| 主题 | 预览 |
|------|------|
| cayman | 橙色顶部栏，简洁现代 |
| slate | 深色主题 |
| minimal | 极简风格 |
| architect | 紫色渐变 |
| midnight | 深蓝夜景 |

更多主题：https://pages-themes.github.io

### 3.3 创建 README.md

```markdown
# 你的博客名称

个人技术分享仓库

## 文章列表

- [文章标题](文章文件名.md)
```

### 3.4 添加 .gitignore（可选）

```gitignore
# 编辑器配置
.obsidian/
.claude/
.trae/

# 系统文件
.DS_Store
Thumbs.db
```

---

## 四、让 Claude Code 撰写文章

### 4.1 基本指令示例

```
请帮我撰写一篇关于 XXX 的技术分享文章，内容包括：
1. 背景介绍
2. 核心概念
3. 实践步骤
4. 注意事项
```

### 4.2 文章格式要求

为了 GitHub Pages 正确渲染，文章需要：

1. **文件名使用英文**：`my-article-name.md`（不要用中文和特殊符号）
2. **开头可添加元数据**（可选）：
   ```markdown
   ---
   title: 文章标题
   ---

   # 正文开始...
   ```

### 4.3 常见问题：中文文件名导致渲染失败

**问题描述：** 文章显示为纯文本，没有样式

**原因：** Jekyll 对中文文件名和特殊字符（冒号、空格）支持不佳

**解决方案：** 文件名改为纯英文

```bash
# 错误示例
Claude MCP工具分享：知识图谱与Everything搜索.md

# 正确示例
claude-mcp-knowledge-graph-everything-search.md
```

---

## 五、发布流程

### 5.1 提交文章到 Git

```bash
# 添加新文章
git add my-article.md

# 提交
git commit -m "新增文章：XXX技术分享"

# 推送到 GitHub
git push
```

### 5.2 更新 README 文章列表

每次发布新文章后，需要在 README.md 中添加链接：

```markdown
## 文章列表

- [第一篇文章](article-1.md)
- [第二篇文章](article-2.md)
```

### 5.3 验证发布

1. 等待 1-3 分钟 GitHub Pages 构建完成
2. 访问 `https://<username>.github.io/<repo-name>/`
3. 点击文章链接确认样式正常

---

## 六、完整实战案例

以下是一次完整的发布过程记录：

### 步骤 1：创建文章

```
用户：请撰写一篇关于 Claude MCP 工具的分享文章
```

Claude Code 创建文件：`claude-mcp-knowledge-graph-everything-search.md`

### 步骤 2：Git 操作

```bash
git add claude-mcp-knowledge-graph-everything-search.md
git commit -m "新增文章：Claude MCP工具分享"
git push
```

### 步骤 3：更新 README

```markdown
- [Claude MCP工具分享：知识图谱与Everything搜索](claude-mcp-knowledge-graph-everything-search.md)
```

### 步骤 4：修复问题

发现问题：文章显示为纯文本

原因：文件名包含中文和冒号

解决：

```bash
mv "Claude MCP工具分享：知识图谱与Everything搜索.md" claude-mcp-knowledge-graph-everything-search.md
git add -A
git commit -m "重命名文章为英文文件名，修复 GitHub Pages 渲染问题"
git push
```

### 步骤 5：添加 .gitignore

```bash
# 创建 .gitignore，忽略编辑器配置文件
git add .gitignore
git commit -m "添加 .gitignore"
git push
```

---

## 七、最佳实践总结

### 7.1 文件命名规范

| 规则 | 示例 |
|------|------|
| 使用小写英文 | `my-article.md` |
| 用连字符分隔单词 | `claude-mcp-guide.md` |
| 避免特殊字符 | ❌ `文章：分享.md` |
| 避免空格 | ❌ `my article.md` |

### 7.2 文章结构模板

```markdown
# 文章标题

## 前言
简要介绍文章背景和目标

## 一、第一章节
### 1.1 小节
内容...

## 二、第二章节
内容...

## 总结
总结要点

## 参考资源
- [链接标题](链接地址)

---
*作者：你的名字*
*日期：YYYY-MM-DD*
```

### 7.3 Git 提交规范

```bash
# 新增文章
git commit -m "新增文章：XXX技术分享"

# 更新文章
git commit -m "更新文章：补充 XXX 内容"

# 修复问题
git commit -m "修复文章：XXX 问题"

# 配置更新
git commit -m "更新 Jekyll 配置"
```

---

## 八、常见问题 FAQ

### Q1: GitHub Pages 显示 404

**可能原因：**
- Pages 未启用或配置错误
- 分支选择错误（应选择 main）
- 还在构建中（等待 1-3 分钟）

**解决：** 检查 Settings → Pages 配置

### Q2: 文章样式不显示

**可能原因：**
- 文件名包含中文或特殊字符
- `_config.yml` 配置错误
- 主题未正确加载

**解决：** 使用英文文件名，检查配置文件

### Q3: Markdown 表格/代码块不渲染

**可能原因：**
- kramdown 配置问题

**解决：** 确保 `_config.yml` 包含：

```yaml
markdown: kramdown
kramdown:
  input: GFM
```

### Q4: 如何查看构建日志

1. 进入仓库 **Actions** 标签
2. 点击最近的 **pages build and deployment**
3. 查看构建详情和错误信息

---

## 九、进阶配置

### 9.1 自定义域名

1. 在仓库根目录创建 `CNAME` 文件
2. 填入你的域名：`blog.yourdomain.com`
3. 在域名服务商配置 CNAME 指向 `<username>.github.io`

### 9.2 添加评论系统

可以使用 Giscus、Utterances 等基于 GitHub Discussions 的评论系统。

### 9.3 添加统计

集成 Google Analytics 或百度统计。

---

## 总结

通过 Claude Code + GitHub Pages 的组合，我们可以：

| 传统方式 | Claude Code 方式 |
|----------|-----------------|
| 手动创建文件 | 自然语言描述即可 |
| 手动编写 Git 命令 | Claude 自动执行 |
| 手动更新 README | Claude 自动更新 |
| 手动排查问题 | Claude 协助诊断 |

核心要点：
1. ✅ 文件名使用纯英文
2. ✅ 配置 `_config.yml` 启用 Jekyll 主题
3. ✅ README.md 维护文章列表
4. ✅ 使用 `.gitignore` 忽略无关文件

---

## 参考资源

- [GitHub Pages 官方文档](https://docs.github.com/en/pages)
- [Jekyll 官方文档](https://jekyllrb.com/docs/)
- [GitHub Pages 主题](https://pages-themes.github.io)
- [Claude Code](https://claude.ai/code)

---
*作者：良义*
*日期：2026-04-04*
