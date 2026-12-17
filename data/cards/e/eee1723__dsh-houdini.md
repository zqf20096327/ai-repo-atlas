# eee1723/dsh-houdini

⭐ 128 · Python · 推送 2026-12-17 · [GitHub](https://github.com/eee1723/dsh-houdini) · 个人维护 · 中文 README

**让 AI Agent 用自然语言构建与维护 Houdini 工程的 DSH 插件**

官方 DeepSeek Harness Desktop 的插件，在 Desktop 中增加 Houdini 模式：Agent 经本机 Bridge 进入 Houdini 主线程串行队列，通过 HOM 调用观察、创建、修改节点网络并交付可编辑工程。覆盖程序化建模、HDA 制作、既有工程修复、Solaris/Karma 渲染、教程重建与独立 hython 计算等方向。会话、模型、账户与文件权限由 Desktop 管理；工程选择、节点修改权限与文件授权分别维护。当前版本面向 Windows x64、DSH 0.3.0-rc.2 与 Houdini 21.0/22.0，仓库尚未声明许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 交付原生节点网络、HIP 与 HDA，而非仅生成脚本或图片
- HOM 调用经本机 Bridge 进入 Houdini 主线程串行队列执行
- 区分执行回执、几何检查与视觉验证等不同事实，未观察内容标记未验证
- 支持独立 hython 进程运行工程副本，不触碰 live 现场

## 适用场景

- 让 Agent 搭建参数化可编辑的程序化资产
- 定位并修复既有网络中的 cook 与依赖问题
- 把确认过的网络整理成 HDA 工具
- 根据本地教程重建可继续修改的教学工程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: DSH-Houdini 是官方 **DeepSeek Harness（DSH）Desktop** 的标准插件。它在 Desktop 中增加一个 **Houdini 模式**，让 Agent 在你明确选择的 Houdini 现场里观
> L29: - **继续使用 DSH。** 会话、模型、账户、任务、文件权限和通用界面都由 Desktop 管理，不复制第二套账户或聊天系统。

## 星数曲线

```mermaid
xychart-beta
    title "eee1723/dsh-houdini 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-13", "2026-12-17"]
    y-axis "stars" 123 --> 129
    line [124, 125, 126, 127, 128, 128]
```

2026-11-18 124 → 2026-12-17 128（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `494578c9e67a` · [字段定义](../../DATASET.md)*
