# krispuckett/halfwild

⭐ 34 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/krispuckett/halfwild) · [官网](https://www.krispuckett.com/halfwild) · 个人维护

**在自己 Mac 上运行所选编码 agent 的 iOS 客户端应用**

Halfwild 是开源 iOS 应用（MIT 许可），通过 SwiftUl 构建界面，用户在 Mac 上运行 Claude Code 或 Codex 等 agent，并借助 Tailscale 使 iPhone 从任意位置连接到该 agent。界面以线程形式组织对话，支持置顶与最近线程、选择题卡片、清单卡片，.Dynamic Island 中显示八个像素动物之一。作者声明不提供支持，用户需自行用编码 agent 协助构建；要求 macOS 26.6+、约 20 GB 空间、Xcode、iOS 27+ 设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持接入 Claude、ChatGPT、Gemini key、本地模型或自定义 agent
- 通过 Tailscale 实现手机远程连接 Mac 上的 agent
- 线程式对话管理，含选择题与清单卡片
- Dynamic Island 像素动物动画，可选免提交谈

## 适用场景

- 在 iPhone 上随时与跑在自己 Mac 上的 agent 对话
- 把提醒、待办交给 agent 保管并让它规划一天
- 让 agent 查看照片或免提交谈

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: Halfwild is open source, and it lets you connect the agent of your choice to a beautiful iOS app.
> L35: - **An agent.** Claude Code with a Claude plan, Codex with a ChatGPT plan, a Gemini key, a model on your Mac, or an

## 星数曲线

```mermaid
xychart-beta
    title "krispuckett/halfwild 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 35
    line [20, 29, 30, 34]
```

2026-12-28 20 → 2027-01-01 34（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2ebedd9ee43f` · [字段定义](../../DATASET.md)*
