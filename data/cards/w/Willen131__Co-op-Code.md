# Willen131/Co-op-Code

⭐ 4 · TypeScript · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/Willen131/Co-op-Code) · 个人维护 · 中文 README

**本地优先的编程多智能体桌面工作区，手机经 Tailscale 配对管理**

基于 T3 Code（MIT）改造的 Electron 桌面应用，在统一工作区内管理用户自行安装配置的 Codex、Claude Code 等智能体的会话、终端输出与 Git 改动；提供 Code 与 Chat 两种模式、任务委派给专家模型、API 委派脱敏与审批、用量/配额统计。会话数据保存在本机，服务默认只监听回环地址；Windows 与 Android 提供安装包，手机经 Tailscale 扫码配对后可查看会话与浏览共享文件。界面默认简体中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体会话、终端与 Git 改动的统一管理
- 手机端经 Tailscale MagicDNS 扫码配对，远程查看会话与文件
- API 委派支持自动脱敏凭据、严格拦截与逐次批准
- Windows/Android 提供安装包，支持从源码构建

## 适用场景

- 在同一工作区管理多个编程智能体的会话与代码改动
- 在 Android 手机上远程查看电脑上的智能体会话和文件
- 对发送到模型 API 的内容做凭据脱敏与审批

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Co-op Code 是一款本地优先的编程多智能体桌面应用。你可以在同一个工作区使用自己配置的 Codex、Claude Code 等智能体，查看会话、代码改动和终端输出。桌面端和 Web 界面默认使用简体中文。
> L10: - **多智能体支持**。Code 模式统一管理项目、智能体会话、终端和 Git 改动。
> L92: Co-op Code 基于 T3 Tools Inc. 以 MIT 许可发布的 T3 Code 改造，提供本地优先的简体中文版。项目许可见 LICENSE，上游原始版权声明和 MIT 许可全文见 THIRD-PARTY-NOTIC

## 星数曲线

```mermaid
xychart-beta
    title "Willen131/Co-op-Code 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-09 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `e8d500364da6` · [字段定义](../../DATASET.md)*
