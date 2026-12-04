# ningbainb/deepseek-harness-desktop

⭐ 977 · JavaScript · BSD-3-Clause · 推送 2026-12-03 · [GitHub](https://github.com/ningbainb/deepseek-harness-desktop) · [官网](https://ningbainb.github.io/deepseek-harness-desktop/) · 个人维护 · 中文 README

**给开发者的 DeepSeek Harness 桌面工作台客户端**

基于官方 DSH 运行时的社区开源桌面客户端（Electron），零配置安装包内置 Node.js、pnpm、Git 与 DSH Runtime。功能覆盖 AI 对话与代码修改、文件预览与编辑、Git 图谱与 SCM 操作、任务看板与定时自动化、Skills/插件生态、SSH/手机远程访问、QQ Bot 接入、用量统计、多套皮肤与桌宠。支持 Windows x64 正式版，macOS arm64 与 Linux x64 为 Preview 且未签名。按 BSD-3-Clause 发布，不修改官方源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零配置安装包，内置 Node.js/Git/pnpm 与 DSH Runtime
- 任务看板交给 DSH Agent Session 执行并保存 Task Run 与 Evidence
- SSH/Web Terminal/SFTP/端口转发与手机远程控制
- Browser Use 与 Computer Use 智能操控，默认关闭且逐次审批

## 适用场景

- 在一个桌面应用中完成 AI 对话、代码修改与 Git 操作
- 通过任务看板与定时任务管理周期性开发维护工作
- 用手机或 SSH 在远程环境接入本机 Harness 工作区
- 通过 QQ Bot 让聊天工具联动本地 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: DeepSeek Harness Desktop 是基于官方 DSH 的社区开源桌面工作台，用于对话、项目、插件和任务自动化。
> L257: 桌面版直接运行 DeepSeek Harness Web Surface，并由桌面宿主管理本地 DSH Runtime。

## 星数曲线

```mermaid
xychart-beta
    title "ningbainb/deepseek-harness-desktop 星数(近 21 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 847 --> 988
    line [888, 891, 858, 918, 927, 929, 930, 932, 935, 936, 941, 949, 950, 952, 954, 957, 962, 964, 968, 974, 977]
```

2026-11-01 888 → 2026-12-04 977（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ca6d01a36ea9` · [字段定义](../../DATASET.md)*
