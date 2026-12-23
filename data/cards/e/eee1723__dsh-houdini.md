# eee1723/dsh-houdini

⭐ 129 · Python · 推送 2026-12-18 · [GitHub](https://github.com/eee1723/dsh-houdini) · 个人维护 · 中文 README

**DSH Desktop 插件：用自然语言构建与维护 Houdini 工程**

DeepSeek Harness Desktop 的官方插件，为 Desktop 增加 Houdini 模式，让 Agent 在用户选定的 Houdini 现场中观察、创建、修改、检查和交付工程。覆盖程序化建模（SOP）、HDA 与参数界面、既有网络修复、COP/Solaris/Karma 渲染、模拟绑定与教程重建；HOM 调用经本机 Bridge 进入 Houdini 主线程串行队列，独立验证走 hython 进程副本。当前仅支持 Windows x64、DSH 0.3.0-rc 系列、Houdini 21/22；API 密钥与外部生成/云转录需在 Desktop 侧单独配置。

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

- 交付可继续编辑的原生节点网络、HIP 与 HDA，而非仅生成脚本或图片
- HOM 调用经本机 Bridge 进入 Houdini 主线程串行队列，非 GUI 线程网络等待
- 独立 hython 进程验证 HIP 副本，不触碰 live 现场
- 区分执行、几何检查、文件写入与视觉验证等不同事实状态

## 适用场景

- 通过对话生成可调参数的程序化资产并保留可编辑网络
- 定位并修复指定网络内的 cook 错误与依赖问题
- 把已确认网络整理为带公共参数的 HDA 工具
- 根据文字/图片/视频教程重建可调整的 Houdini 工程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: DSH-Houdini 是官方 **DeepSeek Harness（DSH）Desktop** 的标准插件。它在 Desktop 中增加一个 **Houdini 模式**，让 Agent 在你明确选择的 Houdini 现场里观
> L30: - **操作真实现场。** 正常 Desktop 路径中的 HOM 调用经本机 Bridge 进入 Houdini 主线程串行队列，不在 GUI 线程做网络等待。

## 星数曲线

```mermaid
xychart-beta
    title "eee1723/dsh-houdini 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-13", "2026-12-22", "2026-12-23"]
    y-axis "stars" 123 --> 130
    line [124, 125, 126, 127, 128, 129, 129]
```

2026-11-24 124 → 2026-12-23 129（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b1cc37789d85` · [字段定义](../../DATASET.md)*
