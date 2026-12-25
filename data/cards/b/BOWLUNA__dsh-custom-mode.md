# BOWLUNA/dsh-custom-mode

⭐ 19 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/BOWLUNA/dsh-custom-mode) · [官网](https://www.npmjs.com/package/dsh-custom-mode) · 个人维护

**编辑 DeepSeek Harness（dsh）助手系统提示词/基础模式/插件开关**

一个面向 DeepSeek Harness（dsh）主机的插件，提供设置页面用于编辑助手的系统提示词、基础模式与插件开关，可创建多个按任务区分的助手。支持 Web/CLI 与桌面两条安装路径，通过固定版本号经 dsh plugin 命令安装；提示词存储于 prompt.md，保存时校验冲突，草稿仅保留在当前浏览器文档内存中。不安装主机、不配置模型凭据，桌面端需在应用插件页安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑助手系统提示词、基础模式与插件开关，多助手按任务分离
- 草稿保护与保存冲突检测，过期保存会被拒绝
- 提供整链路就绪验证流程与版本兼容区间声明

## 适用场景

- 为编码、写作、聊天等不同任务维护独立的 dsh 助手
- 批量调整助手的基础模式与工具/PTC 开关
- 在 Web 与桌面端管理 dsh 插件版本升级

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Edit your DeepSeek Harness (`dsh`) assistants' system prompts, base modes and plugin switches. Keep separate assista
> L27: Start with an installed DeepSeek Harness and a model configured through its own interface. Check `dsh --version` ag
> L35: dsh plugin --profile web add dsh-custom-mode@2.3.2

## 星数曲线

```mermaid
xychart-beta
    title "BOWLUNA/dsh-custom-mode 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-26 17 → 2026-12-25 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `ecc4621e672b` · [字段定义](../../DATASET.md)*
