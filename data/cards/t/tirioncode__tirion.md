# tirioncode/tirion

⭐ 122 · PowerShell · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/tirioncode/tirion) · [官网](https://tirioncode.com) · 组织维护

**桌面与终端通用的免费编码 agent，用自有模型省 token**

由 Sonar（SonarSource）开发的编码 agent，含 Tirion Desktop 与 Tirion CLI 两种形态，接入用户自有的模型服务商或本地模型。通过代码索引回答代码库问题并给出 file:line 定位，内置工具描述精简与代码导航以降低 token 消耗，会话内以 /cost saving 报告节省估算。本仓库仅承载发行版与安装器，源码在私有仓库开发，不接受 PR。产品为专有软件，目前处于 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Desktop 与 CLI 双形态，使用用户自有模型服务商或本地模型
- 基于代码索引回答问题并给出 file:line 位置，无需读取文件
- 内置节省估算报告（/cost saving）与自更新机制
- 安装器校验 SHA-256 与 SonarSource 签名

## 适用场景

- 在终端或桌面用自有模型对代码库提问与修改
- 控制编码 agent 的 token 开销并获得节省报告
- 需要签名校验的受控环境安装编码 agent

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: **Tirion is a free coding agent for your desktop and terminal.**
> L7: By Sonar, now in beta: Tirion Desktop and Tirion CLI use your own model provider, whose usual charges apply, or a lo

## 星数曲线

```mermaid
xychart-beta
    title "tirioncode/tirion 星数(近 18 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 132
    line [14, 16, 22, 28, 33, 49, 53, 60, 62, 66, 81, 94, 114, 118, 119, 121, 122, 122]
```

2026-12-12 14 → 2026-12-31 122（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3988e3561a70` · [字段定义](../../DATASET.md)*
