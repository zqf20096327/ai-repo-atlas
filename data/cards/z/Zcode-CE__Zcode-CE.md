# Zcode-CE/Zcode-CE

⭐ 66 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Zcode-CE/Zcode-CE) · 中文 README

**AI 编程工作台 ZCode 的开源社区版，含桌面/Web/终端 Agent**

基于 zai-org/ZCode（Apache-2.0）逐特性移植的社区维护版本，提供 Electron 桌面应用、无头服务器+浏览器面板（含手机窄屏）与终端 Agent CLI 三种入口。与官方发行版差异集中在：移除遥测、Office 文档与 Computer Use 换用 MIT 开源实现、工具权限精细化管控（危险命令授权粒度可控）。支持远程工作区（SSH/Docker/WSL），官方未随源码分发的能力部分已补齐（如 PDF 制作）。CLI/Web 发行包目前支持 Linux-x64（glibc）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面应用、浏览器界面（含手机窄屏）、终端 Agent CLI 三种入口
- 无遥测设计，工具权限按资源/单个工具精细启停
- 远程工作区支持 SSH / Docker / WSL，远端需 POSIX shell
- Office/PDF 文档能力由随包 Node 载荷实现，零外部依赖

## 适用场景

- 在自托管环境下使用 AI 编程工作台且不想有后台遥测
- 在无桌面环境的服务器上通过浏览器（含手机）操作工作台
- 通过 SSH/Docker 远程工作区管理开发任务
- 参与社区建设并改进官方未开源的部分能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: ZCode-CE 是 AI 编程工作台 **ZCode 的开源社区版**，提供桌面应用、浏览器界面和终端 Agent。本仓库包含客户端、后端服务、共享 UI，以及 Agent CLI 与运行时源码。
> L15: 我们基于 zai-org/ZCode（Apache-2.0）构建，面向希望**完全掌控自己开发环境**的用户，**欢迎社区成员参与建设** —— 功能开发、问题反馈、文档改进都算。

## 星数曲线

```mermaid
xychart-beta
    title "Zcode-CE/Zcode-CE 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 55 --> 67
    line [56, 57, 58, 59, 60, 61, 66, 66]
```

2026-11-19 56 → 2026-12-18 66（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ae65c9a2ffc7` · [字段定义](../../DATASET.md)*
