# dsh-plugin-lab/dsh-workbuddy-bridge

⭐ 53 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge) · [官网](https://www.npmjs.com/package/dsh-workbuddy-bridge) · 组织维护 · 中文 README

**DSH 插件：把 WorkBuddy 桌面 App 的模型接入 DeepSeek Harness**

面向 DeepSeek Harness 用户的插件：读取 WorkBuddy 桌面 App 的本机登录凭据文件，将国内版与国际版的模型分组接入 DSH 模型选择器，无需单独配置 provider。支持推理档位选择与手动检测、积分余额显示、模型显隐配置、图片输入，提供 Web/Desktop/TUI 三种界面。凭据只在本机留存加密副本；前置要求是已安装并登录 WorkBuddy 桌面 App，仅限个人学习研究用途。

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

- 国内版与国际版 App 各自成组，账号与积分互不混用
- 推理档位支持上游声明与手动检测两种途径
- 每条回复显示积分消耗，选择器常驻剩余积分
- 凭据不出本机，浏览器侧不接触令牌

## 适用场景

- 在 DSH 对话窗口里直接使用 WorkBuddy App 账号的模型
- 需要对模型按推理档位切换并查看积分消耗
- 国内版与国际版双账号并行使用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  把 WorkBuddy 桌面 App 的模型接进 DSH 对话窗口
> L24: 各自用自己的账号与积分。模型直接出现在 DSH 的模型选择器里，不必为它单独配一个 provider。
> L54: 前置只有一条：已安装并登录 **WorkBuddy 桌面 App**（国际版为 WorkBuddy AI App）—— 插件复用 App 的登录状态。

## 星数曲线

```mermaid
xychart-beta
    title "dsh-plugin-lab/dsh-workbuddy-bridge 星数(近 20 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-02"]
    y-axis "stars" 17 --> 56
    line [25, 27, 28, 20, 32, 35, 36, 37, 38, 39, 41, 43, 44, 45, 46, 48, 49, 50, 51, 53]
```

2026-10-30 25 → 2026-12-02 53（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `118203b4694b` · [字段定义](../../DATASET.md)*
