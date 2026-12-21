# dsh-plugin-lab/dsh-workbuddy-bridge

⭐ 64 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge) · [官网](https://www.npmjs.com/package/dsh-workbuddy-bridge) · 组织维护 · 中文 README

**把 WorkBuddy 桌面 App 的模型接入 DSH 的插件**

DeepSeek Harness（DSH）的插件，复用 WorkBuddy 桌面 App 本机登录凭据，将国内外两个版本的模型直接接入 DSH 的 Web/Desktop/TUI 对话界面，模型自动出现在模型选择器中。支持推理档位选择与手动检测、积分余额显示、模型显隐配置与图片输入；凭据仅在本机加密存放。前置依赖为已安装并登录 WorkBuddy 桌面 App，仅供个人学习研究使用，不用于商业用途。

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

- 模型分组自动出现在 DSH 模型选择器，无需单独配 provider
- 推理档位可选并可对未声明模型手动检测
- 每条回复显示积分消耗，选择器旁常驻余额
- 凭据不出本机：复用 App 登录状态并加密存放

## 适用场景

- 在 DSH 对话窗口里直接使用 WorkBuddy App 账号的模型
- 国内版与国际版账号并管，各自分组隔离
- 查看每次回复的积分消耗与套餐余额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  把 WorkBuddy 桌面 App 的模型接进 DSH 对话窗口
> L24: 各自用自己的账号与积分。模型直接出现在 DSH 的模型选择器里，不必为它单独配一个 provider。
> L32: - **开箱即用** —— 装完启用，模型分组自己出现。

## 星数曲线

```mermaid
xychart-beta
    title "dsh-plugin-lab/dsh-workbuddy-bridge 星数(近 16 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 45 --> 65
    line [46, 48, 49, 50, 51, 53, 54, 56, 57, 58, 57, 58, 60, 61, 63, 64]
```

2026-11-22 46 → 2026-12-21 64（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4260896f650e` · [字段定义](../../DATASET.md)*
