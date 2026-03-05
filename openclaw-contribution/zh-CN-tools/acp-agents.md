---
summary: "使用 ACP 运行时会话运行 Pi、Claude Code、Codex、OpenCode、Gemini CLI 和其他 harness 代理"
read_when:
  - 通过 ACP 运行编码 harness
  - 在支持线程的通道上设置线程绑定的 ACP 会话
  - 排查 ACP 后端和插件配置问题
  - 从聊天中使用 /acp 命令
title: "ACP 代理"
---

# ACP 代理

[Agent Client Protocol (ACP)](https://agentclientprotocol.com/) 会话让 OpenClaw 可以通过 ACP 后端插件运行外部编码 harness（例如 Pi、Claude Code、Codex、OpenCode 和 Gemini CLI）。

如果你用自然语言要求 OpenClaw "在 Codex 中运行这个" 或 "在线程中启动 Claude Code"，OpenClaw 应该将该请求路由到 ACP 运行时（而不是原生子代理运行时）。

## 快速操作指南

当你需要一个实用的 `/acp` 运行手册时使用：

1. 创建会话：
   - `/acp spawn codex --mode persistent --thread auto`
2. 在绑定的线程中工作（或显式指定该会话 key）。
3. 检查运行时状态：
   - `/acp status`
4. 根据需要调整运行时选项：
   - `/acp model <provider/model>`
   - `/acp permissions <profile>`
   - `/acp timeout <seconds>`
5. 在不替换上下文的情况下引导活动会话：
   - `/acp steer tighten logging and continue`
6. 停止工作：
   - `/acp cancel`（停止当前轮次），或
   - `/acp close`（关闭会话 + 移除绑定）

## 人类快速入门

自然请求示例：

- "在这里的线程中启动一个持久的 Codex 会话并保持专注。"
- "作为一次性 Claude Code ACP 会话运行这个并总结结果。"
- "在线程中使用 Gemini CLI 完成此任务，然后在同一线程中保持后续对话。"

OpenClaw 应该做什么：

1. 选择 `runtime: "acp"`。
2. 解析请求的 harness 目标（`agentId`，例如 `codex`）。
3. 如果请求线程绑定且当前通道支持，将 ACP 会话绑定到线程。
4. 将后续线程消息路由到同一个 ACP 会话，直到取消焦点/关闭/过期。

## ACP 与子代理

当你想要外部 harness 运行时使用 ACP。当你想要 OpenClaw 原生委托运行时使用子代理。

| 方面          | ACP 会话                           | 子代理运行                      |
| ------------- | ----------------------------------- | ------------------------------ |
| 运行时        | ACP 后端插件（例如 acpx）           | OpenClaw 原生子代理运行时       |
| 会话 key      | `agent:<agentId>:acp:<uuid>`        | `agent:<agentId>:subagent:<uuid>` |
| 主要命令      | `/acp ...`                          | `/subagents ...`               |
| 创建工具      | `sessions_spawn` with `runtime:"acp"` | `sessions_spawn`（默认运行时） |

另见 [子代理](/tools/subagents)。

## 线程绑定会话（通道无关）

当通道适配器启用线程绑定时，ACP 会话可以绑定到线程：

- OpenClaw 将线程绑定到目标 ACP 会话。
- 该线程中的后续消息路由到绑定的 ACP 会话。
- ACP 输出返回到同一线程。
- 取消焦点/关闭/归档/TTL 过期会移除绑定。

线程绑定支持是适配器特定的。如果活动通道适配器不支持线程绑定，OpenClaw 会返回明确的不支持/不可用消息。

线程绑定 ACP 所需的功能标志：

- `acp.enabled=true`
- `acp.dispatch.enabled=true`
- 通道适配器 ACP 线程创建标志启用（适配器特定）
  - Discord: `channels.discord.threadBindings.spawnAcpSessions=true`

### 支持线程的通道

- 任何暴露会话/线程绑定功能的通道适配器。
- 当前内置支持：Discord。
- 插件通道可以通过相同的绑定接口添加支持。

## 启动 ACP 会话（接口）

### 从 `sessions_spawn`

使用 `runtime: "acp"` 从代理轮次或工具调用启动 ACP 会话。

```json
{
  "task": "打开仓库并总结失败的测试",
  "runtime": "acp",
  "agentId": "codex",
  "thread": true,
  "mode": "session"
}
```

注意：

- `runtime` 默认为 `subagent`，所以需要显式设置 `runtime: "acp"` 来启动 ACP 会话。
- 如果省略 `agentId`，OpenClaw 会在配置时使用 `acp.defaultAgent`。
- `mode: "session"` 需要 `thread: true` 来保持持久的绑定对话。

接口详情：

- `task`（必需）：发送到 ACP 会话的初始提示。
- `runtime`（ACP 必需）：必须是 `"acp"`。
- `agentId`（可选）：ACP 目标 harness id。如果设置则回退到 `acp.defaultAgent`。
- `thread`（可选，默认 `false`）：在支持的地方请求线程绑定流程。
- `mode`（可选）：`run`（一次性）或 `session`（持久）。
  - 默认是 `run`
  - 如果 `thread: true` 且省略 mode，OpenClaw 可能根据运行时路径默认为持久行为
  - `mode: "session"` 需要 `thread: true`
- `cwd`（可选）：请求的运行时工作目录（由后端/运行时策略验证）。
- `label`（可选）：在会话/横幅文本中使用的操作员可见标签。

### 从 `/acp` 命令

当需要从聊天中进行显式操作员控制时使用 `/acp spawn`。

```text
/acp spawn codex --mode persistent --thread auto
/acp spawn codex --mode oneshot --thread off
/acp spawn codex --thread here
```

关键标志：

- `--mode persistent|oneshot`
- `--thread auto|here|off`
- `--cwd <absolute-path>`
- `--label <name>`

见 [斜杠命令](/tools/slash-commands)。

## 会话目标解析

大多数 `/acp` 操作接受可选的会话目标（`session-key`、`session-id` 或 `session-label`）。

解析顺序：

1. 显式目标参数（或 `/acp steer` 的 `--session`）
   - 尝试 key
   - 然后是 UUID 形状的会话 id
   - 然后是 label
2. 当前线程绑定（如果此对话/线程绑定到 ACP 会话）
3. 当前请求者会话回退

如果没有解析到目标，OpenClaw 返回明确的错误（`Unable to resolve session target: ...`）。

## 创建线程模式

`/acp spawn` 支持 `--thread auto|here|off`。

| 模式   | 行为                                                                                            |
| ------ | ----------------------------------------------------------------------------------------------- |
| `auto` | 在活动线程中：绑定该线程。在线程外：支持时创建/绑定子线程。                                       |
| `here` | 要求当前活动线程；如果不在线程中则失败。                                                          |
| `off`  | 无绑定。会话以未绑定状态启动。                                                                    |

注意अर्थ：

- 在非线程绑定表面上，默认行为实际上是 `off`。
- 线程绑定创建需要通道策略支持（Discord: `channels.discord.threadBindings.spawnAcpSessions=true`）。

## ACP 控制

可用命令系列：

- `/acp spawn`
- `/acp cancel`
- `/acp steer`
- `/acp close`
- `/acp status`
- `/acp set-mode`
- `/acp set`
- `/acp cwd`
- `/acp permissions`
- `/acp timeout`
- `/acp model`
- `/acp reset-options`
- `/acp sessions`
- `/acp doctor`
- `/acp install`

`/acp status` 显示有效的运行时选项，以及在可用时显示运行时级别和后端级别的会话标识符。

某些控制取决于后端能力。如果后端不支持某个控制，OpenClaw 返回明确的不支持控制错误。

## ACP 命令速查表

| 命令              | 作用                                              | 示例                                                        |
| -------------------- | --------------------------------------------------------- | -------------------------------------------------------------- |
| `/acp spawn`         | 创建 ACP 会话；可选线程绑定。                 | `/acp spawn codex --mode persistent --thread auto --cwd /repo` |
| `/acp cancel`        | 取消目标会话的进行中轮次。                 | `/acp cancel agent:codex:acp:<uuid>`                           |
| `/acp steer`         | 向运行中会话发送引导指令。                | `/acp steer --session support inbox prioritize failing tests`  |
| `/acp close`         | 关闭会话并解绑线程目标。                  | `/acp close`                                                   |
| `/acp status`        | 显示后端、模式、状态、运行时选项、能力。 | `/acp status`                                                  |
| `/acp set-mode`      | 设置目标会话的运行时模式。                      | `/acp set-mode plan`                                           |
| `/acp set`           | 通用运行时配置选项写入。                      | `/acp set model openai/gpt-5.2`                                |
| `/acp cwd`           | 设置运行时工作目录覆盖。                   | `/acp cwd /Users/user/Projects/repo`                           |
| `/acp permissions`   | 设置审批策略配置文件。                              | `/acp permissions strict`                                      |
| `/acp timeout`       | 设置运行时超时（秒）。                            | `/acp timeout 120`                                             |
| `/acp model`         | 设置运行时模型覆盖。                               | `/acp model anthropic/claude-opus-4-5`                         |
| `/acp reset-options` | 移除会话运行时选项覆盖。                  | `/acp reset-options`                                           |
| `/acp sessions`      | 列出存储中的最近 ACP 会话。                      | `/acp sessions`                                                |
| `/acp doctor`        | 后端健康、能力、可操作的修复。           | `/acp doctor`                                                  |
| `/acp install`       | 打印确定性安装和启用步骤。             | `/acp install`                                                 |

## 运行时选项映射

`/acp` 有便捷命令和通用设置器。

等效操作：

- `/acp model <id>` 映射到运行时配置键 `model`。
- `/acp permissions <profile>` 映射到运行时配置键 `approval_policy`。
- `/acp timeout <seconds>` 映射到运行时配置键 `timeout`。
- `/acp cwd <path>` 直接更新运行时 cwd 覆盖。
- `/acp set <key> <value>` 是通用路径。
  - 特殊情况：`key=cwd` 使用 cwd 覆盖路径。
- `/acp reset-options` 清除目标会话的所有运行时覆盖。

## acpx harness 支持（当前）

当前 acpx 内置 harness 别名：

- `pi`
- `claude`
- `codex`
- `opencode`
- `gemini`

当 OpenClaw 使用 acpx 后端时，优先使用这些值作为 `agentId`，除非你的 acpx 配置定义了自定义代理别名。

直接使用 acpx CLI 也可以通过 `--agent <command>` 针对任意适配器，但该原始逃生舱口是 acpx CLI 功能（不是正常的 OpenClaw `agentId` 路径）。

## 必需配置

ACP 基线核心：

```json5
{
  acp: {
    enabled: true,
    dispatch: { enabled: true },
    backend: "acpx",
    defaultAgent: "codex",
    allowedAgents: ["pi", "claude", "codex", "opencode", "gemini"],
    maxConcurrentSessions: 8,
    stream: {
      coalesceIdleMs: 300,
      maxChunkChars: 1200,
    },
    runtime: {
      ttlMinutes: 120,
    },
  },
}
```

线程绑定配置是通道适配器特定的。Discord 示例：

```json5
{
  session: {
    threadBindings: {
      enabled: true,
      ttlHours: 24,
    },
  },
  channels: {
    discord: {
      threadBindings: {
        enabled: true,
        spawnAcpSessions: true,
      },
    },
  },
}
```

如果线程绑定 ACP 创建不工作，首先验证适配器功能标志：

- Discord: `channels.discord.threadBindings.spawnAcpSessions=true`

见 [配置参考](/gateway/configuration-reference)。

## acpx 后端的插件设置

安装并启用插件：

```bash
openclaw plugins install @openclaw/acpx
openclaw config set plugins.entries.acpx.enabled true
```

开发期间的本地工作区安装：

```bash
openclaw plugins install ./extensions/acpx
```

然后验证后端健康：

```text
/acp doctor
```

### 固定的 acpx 安装策略（当前行为）

`@openclaw/acpx` 现在强制执行严格的插件本地固定模型：

1. 扩展在 `extensions/acpx/package.json` 中固定精确的 acpx 依赖。
2. 运行时命令固定为插件本地二进制（`extensions/acpx/node_modules/.bin/acpx`），而非全局 `PATH`。
3. 插件配置不暴露 `command` 或 `commandArgs`，因此运行时命令漂移被阻止。
4. 启动时立即将 ACP 后端注册为未就绪。
5. 后台确保作业针对固定版本验证 `acpx --version`。
6. 如果缺失/不匹配，它运行插件本地安装（`npm install --omit=dev --no-save acpx@<pinned>`）并在健康前重新验证。

注意：

- OpenClaw 启动在 acpx 确保运行时保持非阻塞。
- 如果网络/安装失败，后端保持不可用，`/acp doctor` 报告可操作的修复。

见 [插件](/tools/plugin)。

## 故障排除

| 症状                                                                 | 可能原因                                   | 修复                                                        |
| -------------------------------------------------------------------- | ------------------------------------------ | ----------------------------------------------------------- |
| `ACP runtime backend is not configured`                              | 后端插件缺失或禁用。                       | 安装并启用后端插件，然后运行 `/acp doctor`。                |
| `ACP is disabled by policy (acp.enabled=false)`                      | ACP 全局禁用。                             | 设置 `acp.enabled=true`。                                   |
| `ACP dispatch is disabled by policy (acp.dispatch.enabled=false)`    | 从正常线程消息分发被禁用。                 | 设置 `acp.dispatch.enabled=true`。                          |
| `ACP agent "<id>" is not allowed by policy`                          | 代理不在允许列表中。                       | 使用允许的 `agentId` 或更新 `acp.allowedAgents`。           |
| `Unable to resolve session target: ...`                              | 错误的 key/id/label 令牌。                 | 运行 `/acp sessions`，复制确切的 key/label，重试。          |
| `--thread here requires running /acp spawn inside an active ... thread` | 在线程上下文外使用了 `--thread here`。 | 移动到目标线程或使用 `--thread auto`/`off`。                |
| `Only <user-id> can rebind this thread.`                             | 另一个用户拥有线程绑定。                   | 作为所有者重新绑定或使用不同的线程。                        |
| `Thread bindings are unavailable for <channel>.`                     | 适配器缺少线程绑定能力。                   | 使用 `--thread off` 或移动到支持的适配器/通道。             |
| 绑定会话缺失 ACP 元数据                                              | 过期/删除的 ACP 会话元数据。               | 用 `/acp spawn` 重新创建，然后重新绑定/聚焦线程。           |
