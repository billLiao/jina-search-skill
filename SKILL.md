---
name: "jina-search-skill"
description: "Jina AI web search and reading skill for AI agents"
---

# Jina Web Skill

通过命令行 curl 调用 Jina.ai 的 API，为 agent 提供联网搜索和网页内容阅读能力。

## 前置配置

### API Key

- 使用搜索 API 时需要通过 `Authorization: Bearer jina_你的 API 密钥` 请求头传递
- 阅读 API (Reader) 无需认证

## API 说明

### 1. 阅读 API（Reader）- 无需认证

**用途**：提取指定 URL 的网页内容，转换为干净的 Markdown 格式，去除广告和无关元素。

**端点**：`https://r.jina.ai/{目标 URL}`

**命令格式**：

```bash
# Linux/macOS
# 基础阅读（返回 Markdown）
curl -s "https://r.jina.ai/https://example.com/article"

# 阅读并返回 JSON 格式
curl -s -H "Accept: application/json" "https://r.jina.ai/https://example.com/article"

# 去除导航页脚等
curl -s -H "X-Remove-Selector: nav,footer,header" "https://r.jina.ai/https://example.com/article"
```

### 2. 搜索 API（Search）- 需要 API Key

**用途**：搜索互联网，获取与关键词相关的网页结果。

**端点**：`https://s.jina.ai/{搜索关键词}`

**命令格式**：

```bash
# Linux/macOS
# 基础搜索（请将 YOUR_API_KEY 替换为你的实际 API Key）
curl -s -H "Authorization: Bearer jina_YOUR_API_KEY" "https://s.jina.ai/关键词"

# JSON 格式
curl -s -H "Authorization: Bearer jina_YOUR_API_KEY" -H "Accept: application/json" "https://s.jina.ai/关键词"

# 限制结果数量
curl -s -H "Authorization: Bearer jina_YOUR_API_KEY" -H "Accept: application/json" -H "X-Max-Results: 5" "https://s.jina.ai/关键词"
```

## 使用流程

### 场景一：搜索信息（需要 API Key）

当用户需要搜索互联网信息时：

1. **构造搜索关键词**：根据用户问题提取核心关键词，英文关键词效果更佳
2. **执行搜索命令**：调用搜索 API
3. **解析结果**：从返回内容中提取相关信息
4. **深入阅读（可选）**：如果搜索结果中某个链接需要详细了解，使用阅读 API 获取完整内容
5. **整理回复**：将搜索到的信息整理后回复用户

**示例**：

```
用户："帮我查一下 Python 3.13 有什么新特性"

步骤 1 搜索：
curl -s -H "Authorization: Bearer jina_YOUR_API_KEY" -H "Accept: application/json" "https://s.jina.ai/Python+3.13+new+features"

步骤 2 深入阅读：
curl -s "https://r.jina.ai/https://docs.python.org/3.13/whatsnew/3.13.html"

步骤 3 整理信息回复用户
```

### 场景二：阅读指定网页（免费）

当用户提供了具体 URL 需要阅读时：

1. 直接调用阅读 API 解析内容，提取核心信息
2. 根据用户需求总结或展示内容

**示例**：

```
用户："帮我读一下这篇文章 https://example.com/article"

执行：curl -s "https://r.jina.ai/https://example.com/article"
```

## 注意事项

### 关键词优化

- 搜索关键词建议使用英文，效果更好
- 多个关键词用 `+` 连接，如 `Python+async+tutorial`
- 中文关键词需要进行 URL 编码
- 关键词要精炼，避免过长的句子

### 请求限制

- Jina.ai API 有速率限制，避免短时间内大量请求
- 单次返回结果有长度限制，如内容被截断可使用 JSON 格式获取结构化数据
- 如果返回为空或报错，等待几秒后重试

### 输出处理

- 默认返回 Markdown 格式，可直接阅读
- JSON 格式返回包含 `title`、`url`、`content` 等字段，便于程序化处理
- 网页内容可能很长，注意提取关键段落回复用户，不要全文粘贴

### 错误处理

- **401 Unauthorized**：API Key 缺失或无效，检查 Authorization 头
- **429 Too Many Requests**：请求过于频繁，等待 10 秒后重试
- **5xx 错误**：可能是目标网站问题，尝试其他来源
- **内容为空**：可能是 JavaScript 渲染页面，换用其他搜索结果

## 常用搜索模式

| 场景 | 推荐关键词格式 | 示例 |
|------|---------------|------|
| 技术文档 | `{技术名}+documentation+{版本}` | `React+18+documentation` |
| 最新新闻 | `{主题}+latest+news+{年份}` | `AI+latest+news+2026` |
| 教程指南 | `{技术名}+tutorial+{具体主题}` | `Docker+tutorial+compose` |
| 问题排查 | `{错误信息}+solution+{技术栈}` | `CORS+error+solution+nginx` |
| API 文档 | `{服务名}+API+reference` | `OpenAI+API+reference` |
| GitHub 项目 | `{项目名}+github+{语言}` | `fastapi+github+python` |

## 环境变量

- `JINA_API_KEY`: Jina.ai 的 API Key（搜索功能必需）

## 依赖

- `curl`: 命令行工具，用于发送 HTTP 请求