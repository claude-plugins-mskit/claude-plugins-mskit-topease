# mskit-topease

一个 [Claude Code](https://code.claude.com/docs/en/overview) 插件骨架。当前组件均为可运行的**示例**，演示标准结构与调用方式，替换成你的真实逻辑即可。

## 目录结构

```text
.
├── .claude-plugin/
│   └── plugin.json                  # 插件清单：名称、版本、作者等
├── assets/
│   └── icon.png                     # 插件图标（plugin.json 中引用）
├── skills/
│   ├── hello/SKILL.md               # 技能 → /mskit-topease:hello
│   ├── mskit-topease-state/         # → /mskit-topease:mskit-topease-state
│   │   └── SKILL.md                 # 依据客户名单批量改 Topease 客户状态
│   ├── mskit-topease-search-keyword/# → /mskit-topease:mskit-topease-search-keyword
│   │   └── SKILL.md                 # Topease 透视筛选：产品关键字（布尔，最宽）
│   ├── mskit-topease-search-hs/     # → /mskit-topease:mskit-topease-search-hs
│   │   └── SKILL.md                 # Topease 透视筛选：HS编码（布尔，逐级收窄）
│   ├── mskit-topease-search-filter/ # → /mskit-topease:mskit-topease-search-filter
│   │   └── SKILL.md                 # Topease 下方筛选面板：交易时间/次数/企业/联系方式
│   ├── mskit-topease-search-contact/# → /mskit-topease:mskit-topease-search-contact
│   │   └── SKILL.md                 # 查找/填充/导出客户联系人（编排层）
│   └── mskit-topease-export/       # → /mskit-topease:mskit-topease-export
│       └── SKILL.md                 # 导出每日待背调名单（合作状态=已建档，编排层）
├── agents/
│   ├── reviewer.md                     # 子代理 → mskit-topease:reviewer
│   ├── mskit-topease-state-worker.md   # → mskit-topease:mskit-topease-state-worker
│   │                                   # 隔离上下文批量改合作状态（preview/write）
│   ├── mskit-topease-contact-worker.md # → mskit-topease:mskit-topease-contact-worker
│   │                                   # 隔离上下文查找/填充/导出联系人（lookup/fill）
│   └── mskit-topease-export-worker.md  # → mskit-topease:mskit-topease-export-worker
│                                       # 隔离上下文按合作状态筛选并导出每日待背调名单
├── commands/
│   ├── about.md                     # 命令 → /mskit-topease:about
│   ├── mskit-export-customers.md    # → /mskit-topease:mskit-export-customers
│   │                                # 按合作状态导出客户（默认已建档，状态模糊匹配，主会话执行）
│   └── mskit-export-contacts.md     # → /mskit-topease:mskit-export-contacts
│                                    # 按公司名导出客户联系人（主会话执行）
├── hooks/
│   └── hooks.json                   # 生命周期钩子
├── .mcp.json                        # MCP 服务器配置（当前为空）
├── LICENSE
└── README.md
```

> 注意：只有 `plugin.json` 放在 `.claude-plugin/` 内；其他组件必须放在插件根目录下，否则不会被加载。

## 组件速查

| 位置 | 作用 | 调用方式 |
| --- | --- | --- |
| `skills/<name>/SKILL.md` | 技能/工作流，可由模型或用户触发 | `/<plugin>:<name>` |
| `agents/<name>.md` | 子代理，可委派任务 | `<plugin>:<name>` |
| `commands/<name>.md` | 斜杠命令（旧形式技能） | `/<plugin>:<name>` |
| `hooks/hooks.json` | 在生命周期事件（如 `PostToolUse`）运行命令 | 自动触发 |
| `.mcp.json` | 声明 MCP 服务器，为会话提供工具 | `/mcp` 查看 |

## 快速开始

以下命令均在插件根目录执行。

### 1. 校验结构

```bash
claude plugin validate .
```

看到 `√ Validation passed` 即通过。

### 2. 本地加载插件

```bash
claude --plugin-dir .
```

进入会话后试试：

```text
/mskit-topease:hello
/mskit-topease:about
```

修改文件后，在会话中运行 `/reload-plugins` 即可热加载。

### 3. 分享给他人

把插件目录打包成 `.zip` 发给对方（**排除 `.workbuddy`、`.git` 等非插件内容**）：

```bash
cd G:/marketplace/claude-plugins-mskit-topease
zip -r mskit-topease.zip . -x '.workbuddy/*' -x '.git/*' -x 'mskit-topease.zip'
```

对方解压后用以下命令加载即可，无需发布到 marketplace：

```bash
claude --plugin-dir ./mskit-topease
```

## 如何扩展

### 新增技能

在 `skills/` 下新建一个目录并添加 `SKILL.md`：

```markdown
---
name: my-skill
description: 说明这个技能的用途和何时使用它。
---

在这里写技能的具体指令。
```

调用方式：`/mskit-topease:my-skill`。去掉 `disable-model-invocation: true` 可让模型自动触发。

### 新增子代理

在 `agents/` 下新建 `my-agent.md`：

```markdown
---
name: my-agent
description: 何时委派给这个子代理。
model: sonnet
tools: Read, Grep, Glob
---

在这里写子代理的角色与任务。
```

调用方式：`mskit-topease:my-agent`。插件内子代理会忽略 `permissionMode`、`hooks`、`mcpServers`、`initialPrompt` 字段。

### 新增斜杠命令

在 `commands/` 下新建 `my-command.md`，frontmatter 与技能一致。调用方式：`/mskit-topease:my-command`。

### 新增钩子

在 `hooks/hooks.json` 中按事件添加条目（当前示例可替换）：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          { "type": "command", "command": "\"${CLAUDE_PLUGIN_ROOT}/scripts/check.sh\"" }
        ]
      }
    ]
  }
}
```

可用变量：`CLAUDE_PLUGIN_ROOT`、`CLAUDE_PLUGIN_DATA`。钩子在各平台 shell 中运行，Windows 上请相应调整命令。

### 新增 MCP 服务器

编辑 `.mcp.json`：

```json
{
  "mcpServers": {
    "db": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/server.js"]
    }
  }
}
```

加载后用 `/mcp` 确认显示为 `plugin:mskit-topease:db`。

## 命名规则

- 插件 `name` 必须是 kebab-case，不能含空格、`@`、`:` 或路径分隔符。
- 组件调用时的前缀来自 `plugin.json` 中的 `name`，修改名称后所有调用命令同步变化。

## 参考

- [Plugins overview](https://code.claude.com/docs/en/plugins)
- [Create a plugin](https://code.claude.com/docs/en/plugins/create)
- [Plugin components](https://code.claude.com/docs/en/plugins/components)
- [Plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference)
