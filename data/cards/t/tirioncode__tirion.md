# tirioncode/tirion

⭐ 49 · PowerShell · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/tirioncode/tirion) · [官网](https://tirioncode.com) · 组织维护

**面向开发者的桌面与终端编码 agent，可接入自有模型或本地模型**

Tirion 提供 Desktop 与 CLI 两种形态的编码 agent：在会话中回答代码库问题、执行代码检索与导航，并通过代码索引在不读取文件的情况下给出 file:line 级引用；内置工具描述精简与导航功能带来费用节省估算（/cost saving 报告）。模型由用户自备：使用自己的 model provider（费用照常）或本地模型。安装脚本支持 macOS（Apple silicon）、Linux、Windows，并自带更新机制与 SHA-256/签名校验。仓库仅承载发布与安装器，源码在私有仓库开发，不接受 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Desktop 与 CLI 双形态，代码索引检索可给出 file:line 级答案
- 支持接入用户自有 model provider 或本地模型
- 提供会话费用与节省估算报告（/cost saving）
- 安装器校验 SHA-256 与 SonarSource 签名，内置自更新机制

## 适用场景

- 用自然语言查询代码库中函数的位置与调用关系
- 在终端中通过自有模型运行编码 agent
- 控制编码会话的 token 花费并查看节省估算

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Tirion is a free coding agent for your desktop and terminal.**
> L7: By Sonar, now in beta: Tirion Desktop and Tirion CLI use your own model provider, whose usual charges apply, or a lo
> L11: Tirion Desktop, in a session named Shipping fee. A prompt is typed: Which function decides the shipping fee, and wh

## 星数曲线

```mermaid
xychart-beta
    title "tirioncode/tirion 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 11 --> 52
    line [14, 16, 22, 28, 33, 49]
```

2026-12-12 14 → 2026-12-18 49（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `78f3b0f933fa` · [字段定义](../../DATASET.md)*
