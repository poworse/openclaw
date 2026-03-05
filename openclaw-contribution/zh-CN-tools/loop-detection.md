---
title: "工具循环检测"
description: "配置可选的保护机制，防止重复或停滞的工具调用循环"
summary: "如何启用和调整检测重复工具调用循环的保护机制"
read_when:
  - 用户报告代理陷入重复工具调用
  - 你需要调整重复调用保护
  - 你正在编辑代理工具/运行时策略
---

# 工具循环检测

OpenClaw 可以防止代理陷入重复的工具调用模式。
该保护**默认禁用**。

仅在需要时启用，因为在严格设置下它可能阻止合法的重复调用。

## 为什么存在此功能

- 检测不产生进展的重复序列。
- 检测高频无结果循环（相同工具、相同输入、重复错误）。
- 检测已知轮询工具的特定重复调用模式。

## 配置块

全局默认值：

```json5
{
  tools: {
    loopDetection: {
      enabled: false,
      historySize: 20,
      detectorCooldownMs: 12000,
      repeatThreshold: 3,
      criticalThreshold: 6,
      detectors: {
        repeatedFailure: true,
        knownPollLoop: true,
        repeatingNoProgress: true,
      },
    },
  },
}
```

按代理覆盖（可选）：

```json5
{
  agents: {
    list: [
      {
        id: "safe-runner",
        tools: {
          loopDetection: {
            enabled: true,
            repeatThreshold: 2,
            criticalThreshold: 5,
          },
        },
      },
    ],
  },
}
```

### 字段行为

- `enabled`：主开关。`false` 表示不执行循环检测。
- `historySize`：用于分析的最近工具调用数量。
- `detectorCooldownMs`：无进展检测器使用的时间窗口。
- `repeatThreshold`：开始警告/阻止前的最小重复次数。
- `criticalThreshold`：可能触发更严格处理的更强阈值。
- `detectors.repeatedFailure`：检测相同调用路径上的重复失败尝试。
- `detectors.knownPollLoop`：检测已知的轮询式循环。
- `detectors.repeatingNoProgress`：检测无状态变化的高频重复调用。

## 推荐设置

- 从 `enabled: true` 开始，保持默认值不变。
- 如果出现误报：
  - 提高 `repeatThreshold` 和/或 `criticalThreshold`
  - 仅禁用导致问题的检测器
  - 减少 `historySize` 以降低历史上下文的严格程度

## 日志和预期行为

当检测到循环时，OpenClaw 报告循环事件并根据严重程度阻止或抑制下一个工具周期。
这保护用户免受失控的 token 消耗和锁定，同时保留正常的工具访问。

- 优先警告和临时抑制。
- 仅在重复证据积累时升级。

## 注意事项

- `tools.loopDetection` 与代理级覆盖合并。
- 按代理配置完全覆盖或扩展全局值。
- 如果不存在配置，保护机制保持关闭。
