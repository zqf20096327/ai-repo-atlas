# LukasVitek67/czek-ai-alpha

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/LukasVitek67/czek-ai-alpha) · [官网](https://lukasvitek67.github.io/czek-ai-alpha/) · 个人维护

**面向学生的桌面编码 agent 安装器：聚合免费模型**

为教学场景打造的桌面编码 agent 封装：自动安装并配置 OpenCode 与 OmniRoute，接入多家供应商的免费模型。内置基于真实任务测量的模型分级列表（Tierlist）、模型故障切换机制（主模型无响应时下一个接替）、健康检查剔除失效模型，以及逐步引导创建并验证各免费账户 API key 的向导。提供 Windows 安装包/便携版、Linux deb/tar/AppImage，源码运行需 Node.js 22+ 与 Git。ALPHA 版，接口与数据格式可能变更，主要在 Windows 验证。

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

- 自动安装配置 OpenCode（agent）与 OmniRoute（模型路由）
- 基于实际任务测量的模型分级列表（src/model-evidence.json）
- 模型竞速与故障切换：主模型无响应时下一个接替，健康检查剔除失效模型
- 免费账户 API key 创建向导，逐个验证并测试连通

## 适用场景

- 在学校课堂为每个学生免费配置可用的编码 agent
- 在免费模型限额与故障频繁的环境下让 agent 持续工作
- 为一整班学生准备统一的预下载部署（--priprav-tridu）

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **czek-ai** je desktopový kódovací agent (podobně jako Claude Code nebo Codex) nad **free modely** z mnoha
> L17: - **Agent** je OpenCode, **směrování mezi modely** dělá OmniRoute.

## 星数曲线

```mermaid
xychart-beta
    title "LukasVitek67/czek-ai-alpha 星数(近 2 点)"
    x-axis ["2026-12-21", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5a9a0d28f734` · [字段定义](../../DATASET.md)*
