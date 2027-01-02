# dsh-plugin-lab/dsh-workbuddy-bridge

⭐ 73 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge) · [官网](https://www.npmjs.com/package/dsh-workbuddy-bridge) · 组织维护 · 中文 README

**DSH 插件：把 WorkBuddy 桌面 App 模型接入 DSH 使用**

dsh-workbuddy-bridge 是一个 DeepSeek Harness（DSH）插件，读取 WorkBuddy 桌面 App 的登录凭据，将其模型接入 DSH 的模型选择器，无需单独配置 provider。支持国内版与国际版账号分组隔离、推理档位选择与手动检测、积分消耗显示、模型显隐配置与图片输入，提供 Web/Desktop/TUI 三种界面。前置条件是已安装并登录 WorkBuddy 桌面 App；凭据只在本机留存加密副本。仅供个人学习研究使用，需遵守 WorkBuddy 服务条款。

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

- 模型直接出现在 DSH 模型选择器，国内版/国际版分组隔离
- 推理档位支持上游声明值与手动检测两种方式
- 每条回复显示积分消耗，选择器常驻剩余积分
- 凭据不出本机，插件只留本机加密副本

## 适用场景

- 在 DSH 对话窗口中直接调用 WorkBuddy App 已登录账号的模型
- 同一台机器并存国内版与国际版账号并分别管理积分
- 为支持推理档位的模型确认可用的档位参数

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  把 WorkBuddy 桌面 App 的模型接进 DSH 对话窗口
> L24: 各自用自己的账号与积分。模型直接出现在 DSH 的模型选择器里，不必为它单独配一个 provider。

## 星数曲线

```mermaid
xychart-beta
    title "dsh-plugin-lab/dsh-workbuddy-bridge 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 51 --> 75
    line [53, 54, 56, 57, 58, 57, 58, 60, 61, 63, 64, 66, 68, 70, 72, 71, 72, 73, 73]
```

2026-12-04 53 → 2027-01-02 73（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `58fd72476fa2` · [字段定义](../../DATASET.md)*
