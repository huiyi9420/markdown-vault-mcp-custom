# 中文配置指南：Claude Code、OpenCode、Codex、Cursor、Trae

本仓库是 `markdown-vault-mcp` 的自维护版本，额外支持 OpenAI-compatible 向量接口，可用于 SiliconFlow、OpenAI 兼容网关等服务。所有客户端都通过本地 `stdio` MCP Server 启动，核心命令一致。

## 1. 前置条件

先确认本机已安装 `uvx`：

```bash
uvx --version
```

如未安装，推荐先安装 `uv`。macOS 可用：

```bash
brew install uv
```

确认当前仓库可启动：

```bash
uvx --with numpy --with httpx \
  --from git+https://github.com/huiyi9420/markdown-vault-mcp-custom.git \
  markdown-vault-mcp --help
```

## 2. 通用环境变量

把下面路径替换为你的 Markdown 知识库目录。`OPENAI_API_KEY` 不建议写入项目仓库；个人本机配置可以填写，团队共享配置应改用环境变量注入。

```bash
MARKDOWN_VAULT_MCP_SOURCE_DIR=/path/to/your/markdown-vault
MARKDOWN_VAULT_MCP_READ_ONLY=false
MARKDOWN_VAULT_MCP_EMBEDDINGS_PATH=/path/to/your/markdown-vault/.markdown_vault_mcp/embeddings
MARKDOWN_VAULT_MCP_EMBEDDING_PROVIDER=openai
OPENAI_BASE_URL=https://api.siliconflow.cn/v1
OPENAI_EMBEDDING_MODEL=BAAI/bge-m3
OPENAI_API_KEY=<你的 API Key>
```

如只读检索，把 `MARKDOWN_VAULT_MCP_READ_ONLY` 改为 `true`。

## 3. Claude Code

Claude Code 支持项目级 `.mcp.json`，也支持 `claude mcp add-json` 命令。团队共享时建议提交 `.mcp.json`，但不要提交真实密钥。

项目根目录创建 `.mcp.json`：

```json
{
  "mcpServers": {
    "markdown-vault-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--with",
        "numpy",
        "--with",
        "httpx",
        "--from",
        "git+https://github.com/huiyi9420/markdown-vault-mcp-custom.git",
        "markdown-vault-mcp",
        "serve"
      ],
      "env": {
        "MARKDOWN_VAULT_MCP_SOURCE_DIR": "/path/to/your/markdown-vault",
        "MARKDOWN_VAULT_MCP_READ_ONLY": "false",
        "MARKDOWN_VAULT_MCP_EMBEDDINGS_PATH": "/path/to/your/markdown-vault/.markdown_vault_mcp/embeddings",
        "MARKDOWN_VAULT_MCP_EMBEDDING_PROVIDER": "openai",
        "OPENAI_BASE_URL": "https://api.siliconflow.cn/v1",
        "OPENAI_EMBEDDING_MODEL": "BAAI/bge-m3",
        "OPENAI_API_KEY": "<你的 API Key>"
      }
    }
  }
}
```

使用步骤：

1. 替换知识库路径和 `OPENAI_API_KEY`。
2. 进入项目目录运行 `claude`。
3. 在 Claude Code 中执行 `/mcp` 查看连接状态。
4. 如需团队共享，提交 `.mcp.example.json`，每个人复制为自己的本地 `.mcp.json` 后填写密钥。

也可以使用命令添加到用户级配置：

```bash
claude mcp add-json markdown-vault-mcp '{
  "type": "stdio",
  "command": "uvx",
  "args": ["--with", "numpy", "--with", "httpx", "--from", "git+https://github.com/huiyi9420/markdown-vault-mcp-custom.git", "markdown-vault-mcp", "serve"],
  "env": {
    "MARKDOWN_VAULT_MCP_SOURCE_DIR": "/path/to/your/markdown-vault",
    "MARKDOWN_VAULT_MCP_READ_ONLY": "false",
    "MARKDOWN_VAULT_MCP_EMBEDDINGS_PATH": "/path/to/your/markdown-vault/.markdown_vault_mcp/embeddings",
    "MARKDOWN_VAULT_MCP_EMBEDDING_PROVIDER": "openai",
    "OPENAI_BASE_URL": "https://api.siliconflow.cn/v1",
    "OPENAI_EMBEDDING_MODEL": "BAAI/bge-m3",
    "OPENAI_API_KEY": "<你的 API Key>"
  }
}' --scope user
```

## 4. OpenCode

OpenCode 使用 `opencode.json` 的 `mcp` 段。全局配置路径通常是 `~/.config/opencode/opencode.json`；项目级配置可放在项目根目录的 `opencode.json`。

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "markdown-vault-mcp": {
      "type": "local",
      "command": [
        "uvx",
        "--with",
        "numpy",
        "--with",
        "httpx",
        "--from",
        "git+https://github.com/huiyi9420/markdown-vault-mcp-custom.git",
        "markdown-vault-mcp",
        "serve"
      ],
      "enabled": true,
      "environment": {
        "MARKDOWN_VAULT_MCP_SOURCE_DIR": "/path/to/your/markdown-vault",
        "MARKDOWN_VAULT_MCP_READ_ONLY": "false",
        "MARKDOWN_VAULT_MCP_EMBEDDINGS_PATH": "/path/to/your/markdown-vault/.markdown_vault_mcp/embeddings",
        "MARKDOWN_VAULT_MCP_EMBEDDING_PROVIDER": "openai",
        "OPENAI_BASE_URL": "https://api.siliconflow.cn/v1",
        "OPENAI_EMBEDDING_MODEL": "BAAI/bge-m3",
        "OPENAI_API_KEY": "{env:SILICONFLOW_API_KEY}"
      }
    }
  }
}
```

使用步骤：

1. 设置 `SILICONFLOW_API_KEY` 环境变量。
2. 重启 OpenCode。
3. 在对话中要求智能体检索知识库，例如“搜索 Seeyon 插件初始化模式”。

## 5. Codex

Codex 使用 `~/.codex/config.toml`。推荐放到用户级配置，不要放项目仓库。

```toml
[mcp_servers.markdown-vault-mcp]
type = "stdio"
command = "uvx"
args = [
  "--with", "numpy",
  "--with", "httpx",
  "--from", "git+https://github.com/huiyi9420/markdown-vault-mcp-custom.git",
  "markdown-vault-mcp",
  "serve"
]

[mcp_servers.markdown-vault-mcp.env]
MARKDOWN_VAULT_MCP_SOURCE_DIR = "/path/to/your/markdown-vault"
MARKDOWN_VAULT_MCP_READ_ONLY = "false"
MARKDOWN_VAULT_MCP_EMBEDDINGS_PATH = "/path/to/your/markdown-vault/.markdown_vault_mcp/embeddings"
MARKDOWN_VAULT_MCP_EMBEDDING_PROVIDER = "openai"
OPENAI_BASE_URL = "https://api.siliconflow.cn/v1"
OPENAI_EMBEDDING_MODEL = "BAAI/bge-m3"
OPENAI_API_KEY = "<你的 API Key>"
PATH = "/Users/yourname/.local/bin:/opt/homebrew/bin:/usr/bin:/bin"
```

配置后重启 Codex。若 `uvx` 找不到，把 `command` 改成 `uvx` 的绝对路径：

```bash
which uvx
```

## 6. Cursor

Cursor 支持项目级 `.cursor/mcp.json` 和用户级 MCP 配置。团队共享建议提交 `.cursor/mcp.example.json`，每个人复制为自己的本地配置并填写路径和密钥。

项目根目录创建 `.cursor/mcp.json`：

```json
{
  "mcpServers": {
    "markdown-vault-mcp": {
      "command": "uvx",
      "args": [
        "--with",
        "numpy",
        "--with",
        "httpx",
        "--from",
        "git+https://github.com/huiyi9420/markdown-vault-mcp-custom.git",
        "markdown-vault-mcp",
        "serve"
      ],
      "env": {
        "MARKDOWN_VAULT_MCP_SOURCE_DIR": "/path/to/your/markdown-vault",
        "MARKDOWN_VAULT_MCP_READ_ONLY": "false",
        "MARKDOWN_VAULT_MCP_EMBEDDINGS_PATH": "/path/to/your/markdown-vault/.markdown_vault_mcp/embeddings",
        "MARKDOWN_VAULT_MCP_EMBEDDING_PROVIDER": "openai",
        "OPENAI_BASE_URL": "https://api.siliconflow.cn/v1",
        "OPENAI_EMBEDDING_MODEL": "BAAI/bge-m3",
        "OPENAI_API_KEY": "<你的 API Key>"
      }
    }
  }
}
```

使用步骤：

1. 打开 Cursor Settings。
2. 进入 MCP 页面，确认 `markdown-vault-mcp` 已加载。
3. 如果显示启动失败，优先检查 `uvx` 是否在 Cursor 的 `PATH` 中；必要时把 `command` 改成绝对路径。

## 7. Trae

Trae 支持手动添加 MCP Server。推荐在 AI 侧边栏进入 MCP 设置，选择“手动添加”，粘贴下面的 JSON。

```json
{
  "mcpServers": {
    "markdown-vault-mcp": {
      "command": "uvx",
      "args": [
        "--with",
        "numpy",
        "--with",
        "httpx",
        "--from",
        "git+https://github.com/huiyi9420/markdown-vault-mcp-custom.git",
        "markdown-vault-mcp",
        "serve"
      ],
      "env": {
        "MARKDOWN_VAULT_MCP_SOURCE_DIR": "/path/to/your/markdown-vault",
        "MARKDOWN_VAULT_MCP_READ_ONLY": "false",
        "MARKDOWN_VAULT_MCP_EMBEDDINGS_PATH": "/path/to/your/markdown-vault/.markdown_vault_mcp/embeddings",
        "MARKDOWN_VAULT_MCP_EMBEDDING_PROVIDER": "openai",
        "OPENAI_BASE_URL": "https://api.siliconflow.cn/v1",
        "OPENAI_EMBEDDING_MODEL": "BAAI/bge-m3",
        "OPENAI_API_KEY": "<你的 API Key>"
      }
    }
  }
}
```

使用步骤：

1. 打开 Trae AI 侧边栏。
2. 进入设置中的 MCP 页面。
3. 点击添加，选择手动添加。
4. 粘贴 JSON 并保存。
5. 在 `Builder with MCP` 或自定义智能体中启用该 MCP Server。

## 8. 初始化索引与语义检索

首次使用前建议手动构建索引，避免客户端首次连接等待过久：

```bash
export MARKDOWN_VAULT_MCP_SOURCE_DIR=/path/to/your/markdown-vault
export MARKDOWN_VAULT_MCP_EMBEDDINGS_PATH=/path/to/your/markdown-vault/.markdown_vault_mcp/embeddings
export MARKDOWN_VAULT_MCP_EMBEDDING_PROVIDER=openai
export OPENAI_BASE_URL=https://api.siliconflow.cn/v1
export OPENAI_EMBEDDING_MODEL=BAAI/bge-m3
export OPENAI_API_KEY=<你的 API Key>

uvx --with numpy --with httpx \
  --from git+https://github.com/huiyi9420/markdown-vault-mcp-custom.git \
  markdown-vault-mcp index --force --source-dir "$MARKDOWN_VAULT_MCP_SOURCE_DIR"
```

验证语义检索：

```bash
uvx --with numpy --with httpx \
  --from git+https://github.com/huiyi9420/markdown-vault-mcp-custom.git \
  markdown-vault-mcp search -m semantic -n 3 "插件初始化 配置读取"
```

看到搜索结果即表示向量检索可用。

## 9. 常见问题

### 客户端提示找不到 `uvx`

GUI 工具通常不会读取你的 shell 初始化文件。运行：

```bash
which uvx
```

然后把配置里的 `command` 改为输出的绝对路径，例如 `/opt/homebrew/bin/uvx`。

### 语义检索为空或退化为关键词检索

检查以下项：

- `MARKDOWN_VAULT_MCP_EMBEDDINGS_PATH` 是否已配置。
- `MARKDOWN_VAULT_MCP_EMBEDDING_PROVIDER` 是否为 `openai`。
- `OPENAI_BASE_URL` 是否包含 `/v1`，不要写成 `/v1/embeddings`。
- `OPENAI_EMBEDDING_MODEL` 是否为兼容服务支持的 embedding 模型。
- 是否已经执行过 `markdown-vault-mcp index --force`。

### 团队共享时如何处理密钥

推荐共享不含密钥的示例文件，例如 `.mcp.example.json`。每个人在自己的用户级配置或本地忽略文件中填写 `OPENAI_API_KEY`。不要把真实 API Key、客户地址、账号密码提交到 Git。

### 公开仓库是否还需要 GitHub 权限

当前仓库已公开，普通用户不需要 GitHub 私有仓库权限即可通过 `uvx --from git+https://github.com/huiyi9420/markdown-vault-mcp-custom.git` 安装。只有推送代码或维护仓库时才需要写权限。

## 10. 参考链接

- Claude Code MCP：<https://docs.claude.com/en/docs/claude-code/mcp>
- OpenCode MCP Servers：<https://thdxr.dev.opencode.ai/docs/mcp-servers/>
- Cursor MCP：<https://docs.cursor.com/zh/context/mcp>
- Trae MCP FAQ：<https://forum.trae.cn/t/topic/65>
