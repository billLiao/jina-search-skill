# Jina Search Skill

为 AI Agent 提供的 Jina.ai 联网搜索和网页阅读技能。

## 功能特性

- 🔍 **网页搜索** - 通过 Jina Search API 搜索互联网
- 📖 **网页阅读** - 提取网页内容，转换为干净的 Markdown 格式
- 🆓 **免费阅读** - 阅读 API 无需认证即可使用
- ⚡ **简单高效** - 基于 curl 命令行，无需额外依赖

## 快速开始

### 前置要求

- curl 命令行工具
- Jina.ai API Key（仅搜索功能需要）

### 获取 API Key

1. 访问 [Jina.ai](https://jina.ai/) 注册账号
2. 在 Dashboard 获取 API Key

### 使用示例

```bash
# 搜索信息（需要 API Key）
curl -s -H "Authorization: Bearer jina_YOUR_API_KEY" "https://s.jina.ai/Python+3.13+new+features"

# 阅读网页（免费）
curl -s "https://r.jina.ai/https://example.com/article"
```

## 在 nanobot 中使用

将 `SKILL.md` 文件复制到你的 nanobot skills 目录：

```bash
cp SKILL.md ~/.nanobot/workspace/skills/jina-search-skill/SKILL.md
```

## 文档

详细使用说明请参考 [SKILL.md](./SKILL.md)

## 许可证

MIT License