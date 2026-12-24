# PerryLink/dsh-auto-review

⭐ 262 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/PerryLink/dsh-auto-review) · [官网](https://www.npmjs.com/package/dsh-auto-review) · 个人维护 · 中文 README

**DeepSeek Harness 审批链上的第二模型只读复核插件**

面向 DeepSeek Harness 宿主的社区插件（与 DeepSeek 官方无关）：当动作越过沙箱边界且命中 ai 策略时，启动只读审查子代理（仅 read/glob/grep）读取工作区证据与脱敏参数，返回 {decision, reason, riskLevel} 结构化裁决；超时/崩溃/畸形输出按 fallbackPolicy 失败关闭。可选本机 Phocinae 非生成式决策后端。审计事件写入会话日志可完整回放；附 dsh-eval 评估 CLI 与独立 MCP 服务器。声明为建议性策略、非安全内核，要求宿主 0.3.0-rc.4 与 Node 24.9.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读审查子代理返回结构化 allow/deny 裁决，拒绝理由反馈给调用模型
- 失败关闭默认策略与可审计标记（[auto-review] 系列注入）
- 可选本机 Phocinae 后端：91 命令基准 58 条破坏性命令 0 条放行
- 附 dsh-eval 评估 CLI 与供 Claude Desktop/Codex 消费的 MCP 服务器

## 适用场景

- 让第二模型复核 AI 代理越界执行 bash/write 的审批请求
- 为代理工具调用建立可从会话日志重建的审计链
- 用 dsh-eval 在 CI 中对代理会话做回归与压测断言

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的第二模型 AI 审批插件：当动作越过沙箱边界，一个只读审查子代理（或本地 Phocinae 决策模型）读取证据并返回带理由的裁决，默认失败关闭。在 `>=0.3.0-rc.4` 宿主上开箱
> L31: `dsh-auto-review` 的核心是 **DeepSeek Harness 审批审查插件**（随包另附两个可选伴生 CLI：`dsh-eval` 代理评估引擎与 `dsh-auto-review-mcp` 规则缓存版独立 
> L92: `dsh-auto-review` 在 `approval/request` answerer 链上加入第二模型：

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-auto-review 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 254 --> 263
    line [255, 256, 257, 259, 260, 261, 262, 262]
```

2026-11-25 255 → 2026-12-24 262（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a7db7782ab7c` · [字段定义](../../DATASET.md)*
