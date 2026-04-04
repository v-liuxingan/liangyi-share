---
title: Claude MCP工具分享：知识图谱与Everything搜索
description: 让 Claude 拥有"长期记忆"和"极速文件搜索"能力。通过 MCP 工具实现跨会话记忆持久化，利用 Everything 索引实现毫秒级全盘搜索。
---

# 让 Claude 拥有"长期记忆"和"极速文件搜索"能力

## 前言

如果你用过 Claude Code 或 Claude Desktop，你可能会发现一个痛点：每次对话都是全新的开始，Claude 不记得你之前告诉过它的事情。另外，当需要查找本地文件时，Claude 只能通过 Glob/Grep 等工具逐个目录搜索，效率较低。

本文将分享如何通过 MCP (Model Context Protocol) 工具解决这两个问题，让 Claude 获得：
1. **长期记忆能力** - 跨会话记住你的偏好、项目信息、学习进度等
2. **极速文件搜索能力** - 利用 Everything 索引实现毫秒级全盘搜索

---

## 一、准备工作

### 1.1 前置条件

| 组件 | 要求 | 说明 |
|------|------|------|
| Claude Code / Claude Desktop | 已安装 | MCP 客户端 |
| Node.js | v18+ | 运行 MCP 服务器 |
| npm / npx | 随 Node.js 安装 | 包管理器 |
| uv / uvx | Python 包管理器 | 用于 Everything Search |
| Everything | 已安装并运行 | Windows 文件索引工具 |

> ⚠️ **重要提示**：安装 MCP 工具只是第一步，**必须配置 CLAUDE.md** 才能让 Claude 自动调用这些工具！详见第四章。

### 1.2 下载 Everything SDK

Everything Search MCP 需要 Everything SDK 的 DLL 文件：

1. 访问 [Everything SDK 下载页面](https://www.voidtools.com/support/everything/sdk/)
2. 下载 SDK 压缩包
3. 解压后找到 `Everything64.dll` 文件
4. 记住该文件的路径（如：`E:\software\Everything-SDK\dll\Everything64.dll`）

---

## 二、安装配置

### 2.1 创建 MCP 配置文件

MCP 配置文件位置：
- **Claude Code**: `C:\Users\<用户名>\.claude\mcp.json`
- **Claude Desktop**: `%APPDATA%\Claude\claude_desktop_config.json`

如果文件不存在，请新建一个。

### 2.2 完整配置示例

```json
{
  "mcpServers": {
    "Knowledge Graph Memory": {
      "command": "npx",
      "args": ["-y", "@itseasy21/mcp-knowledge-graph"],
      "env": {
        "MEMORY_FILE_PATH": "E:\\develop\\Agent\\memory\\global.json"
      }
    },
    "everything-search": {
      "command": "uvx",
      "args": ["mcp-server-everything-search"],
      "env": {
        "EVERYTHING_SDK_PATH": "E:\\software\\Everything-SDK\\dll\\Everything64.dll"
      },
      "type": "stdio"
    }
  }
}
```

### 2.3 配置说明

#### Knowledge Graph Memory

| 参数 | 说明 |
|------|------|
| `command` | 使用 `npx` 运行 npm 包 |
| `args` | 包名 `@itseasy21/mcp-knowledge-graph` |
| `MEMORY_FILE_PATH` | 知识图谱数据存储位置（自定义路径） |

#### Everything Search

| 参数 | 说明 |
|------|------|
| `command` | 使用 `uvx` 运行 Python 包 |
| `args` | 包名 `mcp-server-everything-search` |
| `EVERYTHING_SDK_PATH` | Everything SDK DLL 文件路径 |

### 2.4 重启并验证

配置完成后，重启 Claude Code 或 Claude Desktop 使配置生效。

**验证 MCP 工具是否加载成功：**

1. 启动 Claude 后，观察启动日志是否显示 MCP 服务器连接成功
2. 在对话中询问 Claude：「你现在有哪些 MCP 工具可用？」
3. 如果配置正确，Claude 会列出 `Knowledge Graph Memory` 和 `everything-search` 相关工具

> ⚠️ **注意**：此时 Claude 只知道有这些工具，但不会主动使用。必须配置 CLAUDE.md 添加指令，详见第四章。

---

## 三、功能详解

### 3.1 Knowledge Graph Memory - 长期记忆

#### 核心能力

| 工具                 | 功能              |
| ------------------ | --------------- |
| `create_entities`  | 创建实体（人物、项目、技术等） |
| `create_relations` | 建立实体间关系         |
| `add_observations` | 为实体添加观察记录       |
| `search_nodes`     | 搜索知识图谱          |
| `read_graph`       | 读取完整知识图谱        |
| `open_nodes`       | 打开特定实体详情        |

#### 使用场景

**场景一：用户偏好记忆**

```
用户：我喜欢用 IntelliJ IDEA 作为 Java 开发工具，项目通常使用 Maven 构建。

Claude 会自动：
1. 创建"用户偏好"实体
2. 记录"IntelliJ IDEA"、"Maven"等观察
3. 下次对话时能记住这些偏好
```

**场景二：项目信息持久化**

```
用户：我的项目叫 skillsLearning，是一个技能学习平台，技术栈是 Vue3 + Spring Boot。

Claude 会自动：
1. 创建"skillsLearning"项目实体
2. 记录技术栈信息
3. 建立"用户"与"项目"的关系
```

**场景三：学习进度跟踪**

```
用户：我刚完成了 JVM 类加载机制的学习，掌握了双亲委派模型。

Claude 会自动：
1. 更新"JVM学习项目"实体
2. 添加学习进度观察
3. 记录"类加载机制"知识点实体
```

#### 数据存储格式

知识图谱以 JSON 格式存储，每条记录包含：
- `type`: 实体/关系
- `entityType`: 实体类型（人物、项目、技术、知识点等）
- `name`: 实体名称
- `observations`: 观察记录数组
- `createdAt`: 创建时间
- `version`: 版本号

### 3.2 Everything Search - 极速文件搜索

#### 核心能力

| 特性 | 说明 |
|------|------|
| 毫秒级搜索 | 利用 Everything 已建立的索引 |
| 支持通配符 | `*.js`、`test*` 等 |
| 支持正则表达式 | 高级搜索模式 |
| 布尔运算符 | AND、OR、NOT |
| 路径过滤 | 在特定目录中搜索 |
| 文件属性过滤 | 按大小、日期、类型等过滤 |

#### 搜索语法速查

| 语法 | 示例 | 说明 |
|------|------|------|
| 空格 | `java spring` | AND 搜索 |
| `\|` | `vue\|react` | OR 搜索 |
| `!` | `!node_modules` | NOT 排除 |
| `*` | `*.md` | 通配符 |
| `ext:` | `ext:json` | 按扩展名 |
| `path:` | `path:E:\projects` | 指定路径 |
| `size:` | `size:>100mb` | 按大小 |
| `dm:` | `dm:today` | 按修改日期 |

#### 使用场景

**场景一：快速定位配置文件**

```
用户：找一下我电脑上所有的 mcp.json 配置文件

Claude：正在搜索...
找到 3 个配置文件：
1. C:\Users\admin\.claude\mcp.json
2. C:\Users\admin\AppData\Roaming\Trae\User\...
3. E:\develop\project\config\mcp.json
```

**场景二：查找最近修改的文档**

```
用户：帮我找今天修改过的 Markdown 文件

Claude：正在搜索...
找到 15 个今天修改的 .md 文件：
1. E:\develop\Agent\notes\JVM.md
2. C:\Users\admin\md\learning\index.md
...
```

**场景三：排除特定目录搜索**

```
用户：搜索所有 Java 文件，但不要 node_modules 目录里的

Claude 搜索语法：ext:java !node_modules
找到 1,234 个文件...
```

---

## 四、关键步骤：配置 CLAUDE.md 自动化指令

> ⚠️ **重要**：仅仅安装 MCP 工具是不够的！Claude 不会自动调用这些工具，必须在 CLAUDE.md 中添加明确的指令告诉 Claude 如何使用它们。

### 4.1 为什么需要 CLAUDE.md？

MCP 工具只是给 Claude 提供了能力，但 Claude 不知道**什么时候**、**如何**使用这些能力。通过 CLAUDE.md 可以：

1. **定义触发规则**：什么情况下 Claude 应该调用记忆工具
2. **规范调用流程**：按照什么步骤执行记忆操作
3. **指定工具优先级**：文件搜索时优先使用 Everything

### 4.2 CLAUDE.md 配置位置

| 位置 | 作用范围 | 路径示例 |
|------|----------|----------|
| 用户全局目录 | 所有项目 | `C:\Users\<用户名>\.claude\CLAUDE.md` |
| 项目根目录 | 当前项目 | `E:\project\.claude\CLAUDE.md` |

### 4.3 完整 CLAUDE.md 配置示例

```markdown
# Claude 指令

每次交互遵循以下步骤，以使用长期记忆功能：

1. **用户识别**：假设与 良义 交互，未识别则主动识别

2. **记忆检索**：对话开始时说"正在回忆..."，使用 search_nodes 检索相关信息

3. **记忆收集**：关注用户信息：身份、行为、偏好、目标、人际关系

4. **记忆更新**：获取新信息后使用 MCP 工具更新：
   - create_entities：创建实体
   - create_relations：建立关系
   - add_observations：添加观察

## 本地文件搜索最佳实践

- **优先使用 everything-search**（MCP工具：mcp__everything-search__search）
- 原因：Everything 已对全机文件建立索引，查询效率极高
- 相比 Glob、Grep、find 等传统工具更快
- 支持通配符、正则表达式、布尔运算符等高级搜索语法
```

### 4.4 指令详解

#### 记忆系统指令

| 步骤 | 指令内容 | 目的 |
|------|----------|------|
| 用户识别 | 假设与 [用户名] 交互 | 建立用户上下文，便于关联记忆 |
| 记忆检索 | 说"正在回忆..." + search_nodes | 让用户感知 Claude 正在查询历史记忆 |
| 记忆收集 | 关注用户信息 | 明确哪些信息值得记录 |
| 记忆更新 | create_entities/relations/observations | 将新信息持久化到知识图谱 |

#### 文件搜索指令

| 指令 | 说明 |
|------|------|
| 优先使用 everything-search | 明确工具优先级 |
| 说明工具名称 | `mcp__everything-search__search` 是实际的工具调用名 |
| 对比传统工具 | 让 Claude 理解为什么优先选择 Everything |

### 4.5 效果对比

| 场景 | 无 CLAUDE.md | 有 CLAUDE.md |
|------|-------------|--------------|
| 新对话开始 | Claude 从零开始，不记得任何信息 | Claude 自动检索记忆，说"正在回忆..." |
| 查找文件 | Claude 使用 Glob/Grep 逐目录搜索 | Claude 优先调用 Everything，毫秒级响应 |
| 学习新知识 | 信息随对话结束丢失 | Claude 自动创建实体，持久化存储 |
| 用户偏好 | 每次都要重新说明 | Claude 记住偏好，主动应用 |

### 4.6 多项目管理

可以为不同项目设置独立的知识图谱存储：

```json
{
  "mcpServers": {
    "Knowledge Graph Memory": {
      "command": "npx",
      "args": ["-y", "@itseasy21/mcp-knowledge-graph"],
      "env": {
        "MEMORY_FILE_PATH": "E:\\develop\\Agent\\memory\\global.json"
      }
    },
    "Project Memory": {
      "command": "npx",
      "args": ["-y", "@itseasy21/mcp-knowledge-graph"],
      "env": {
        "MEMORY_FILE_PATH": "E:\\develop\\projects\\current\\memory.json"
      }
    }
  }
}
```

---

## 五、实际效果展示

### 5.1 记忆检索效果

```
用户：我之前学习的 JVM 进度怎么样了？

Claude：正在回忆...
[使用 search_nodes 检索 "JVM"]

根据知识图谱记录，你的 JVM 学习进度如下：

📚 JVM学习项目
- 已完成：类加载机制、运行时数据区
- 掌握程度：概念记忆 95%、原理理解 95%
- 当前阶段：Intermediate 📚
- 下一步：执行引擎深入学习

关联知识点：
- 双亲委派模型 ✅
- 三级缓存 ✅
- 运行时数据区结构 ✅
```

### 5.2 文件搜索效果

```
用户：帮我找一下所有关于 Spring Security 的笔记

Claude：[使用 everything-search 搜索 "spring security ext:md"]

找到 23 个相关笔记：
📁 springsecurity笔记/
  ├── 01-用户认证.md
  ├── 02-访问授权.md
  ├── ...
  └── 19-OAuth2实践.md

最近修改的是 12-OAuth2协议.md（3天前）
```

---

## 六、注意事项

### 6.1 Everything Search

1. **Windows 专属**：Everything 仅支持 Windows 系统
2. **需保持运行**：Everything 软件需要保持运行状态才能使用索引
3. **SDK 路径**：确保 `EVERYTHING_SDK_PATH` 指向正确的 DLL 文件
4. **权限问题**：某些系统目录可能需要管理员权限

### 6.2 Knowledge Graph Memory

1. **存储位置**：确保 `MEMORY_FILE_PATH` 目录存在且有写入权限
2. **数据备份**：定期备份 JSON 文件，避免数据丢失
3. **数据量控制**：知识图谱会随时间增长，可定期清理过期信息
4. **隐私考虑**：敏感信息不应存入知识图谱

---

## 七、总结

通过配置这两个 MCP 工具，Claude 获得了：

| 能力 | 工具 | 效果 |
|------|------|------|
| 长期记忆 | Knowledge Graph Memory | 跨会话记住用户信息、项目状态、学习进度 |
| 极速搜索 | Everything Search | 毫秒级全盘文件搜索 |

这两个能力的组合，让 Claude 从一个"每次对话都从零开始"的助手，变成了一个"记得你、懂你"的智能伙伴。

---

## 参考资源

- [mcp-everything-search 官方仓库](https://github.com/mamertofabian/mcp-everything-search)
- [Everything 官网](https://www.voidtools.com/)
- [MCP 协议规范](https://modelcontextprotocol.io/)
- [@itseasy21/mcp-knowledge-graph](https://www.npmjs.com/package/@itseasy21/mcp-knowledge-graph)

---

*作者：良义
*日期：2026-04-04*
