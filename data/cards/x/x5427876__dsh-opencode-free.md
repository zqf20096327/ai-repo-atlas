# x5427876/dsh-opencode-free

⭐ 13 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/x5427876/dsh-opencode-free) · [官网](https://www.npmjs.com/package/dsh-opencode-free) · 个人维护

**DSH 插件：匿名或带密钥使用 OpenCode Zen 免费模型**

面向 DeepSeek Harness（DSH）的非官方插件，将 OpenCode Zen 的免费档模型接入 DSH 模型选择器，无需安装 OpenCode 或另起服务。默认匿名访问，插件按 Zen 免费档判定依据（工具声明、env 块、TLS 等）调整匿名请求；也支持可选 Zen API key（仅付费模型）。模型列表懒刷新自 Zen 官方目录，支持可用性探测、流式、推理与工具调用。要求 DSH 精确版本 0.2.2-rc.5 与 Node.js 特定版本，匿名通道随时可能失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 匿名请求按 Zen 免费档判定规则进行请求整形
- 模型列表跟随 Zen 官方目录懒刷新，失败保留缓存
- 支持流式、reasoning、工具调用、用量与取消
- 提供可用性探测与延迟显示，配额耗尽不移除模型

## 适用场景

- 在 DeepSeek Harness 中直接选用 OpenCode Zen 免费档模型
- 用 Zen API key 接入付费模型并管理配额
- 在模型选择器中探测各免费模型的可用性与延迟

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Use free OpenCode Zen models in DeepSeek
> L31: - **Native in DSH.** Models appear under **OpenCode Zen Free** with streaming,
> L143: `opencode-zen-free` provider through DSH's `PiAiAdapter` and uses pi-ai transports

## 星数曲线

```mermaid
xychart-beta
    title "x5427876/dsh-opencode-free 星数(近 11 点)"
    x-axis ["2026-10-25", "2026-10-27", "2026-10-30", "2026-11-06", "2026-11-12", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15"]
    y-axis "stars" 4 --> 14
    line [5, 6, 7, 5, 10, 11, 12, 13, 12, 13, 13]
```

2026-10-25 5 → 2026-12-15 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `17e0444bb343` · [字段定义](../../DATASET.md)*
