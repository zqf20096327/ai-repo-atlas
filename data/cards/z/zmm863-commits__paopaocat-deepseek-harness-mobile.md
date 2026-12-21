# zmm863-commits/paopaocat-deepseek-harness-mobile

⭐ 28 · Dart · MIT · 推送 2026-12-18 · [GitHub](https://github.com/zmm863-commits/paopaocat-deepseek-harness-mobile) · [官网](https://github.com/zmm863-commits/paopaocat-deepseek-harness-mobile/releases/latest) · 个人维护 · 中文 README

**在 Android 手机本地运行 DeepSeek Harness 智能体运行时的 Flutter 应用**

将上游 DeepSeek Harness（DSH）引擎通过 Node 运行时（libnode.so）与 dsh-runtime.zip 整包打包进 Android APK，首启解压到应用私有目录后离线运行；除调用模型 API 外不依赖服务器。UI 用 Flutter 实现，通过 ACP stdio 协议与 DSH 进程通信，支持流式输出、工具调用审批、文件产物收纳，可生成 PPT/Word/Excel/图片/视频。另含本地大模型加载、免 Key 免费模型通道、内置无线调试配对的屏幕助手。README 明确声明非 DeepSeek 官方项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整机搬运 DSH 运行时：libnode.so + dsh-runtime.zip 打包进 APK，离线运行
- 采用 ACP 协议（session/cancel/resume/request_permission）实现会话中断续传与权限审批
- 支持云端与本地大模型分组，提供免 Key 免费模型通道（Pollinations）
- 内置 Shizuku 核心能力的屏幕助手，Agent 可操作手机

## 适用场景

- 在手机上通过对话让智能体生成 PPT、Word、Excel 等真实文件
- 无服务器环境下本地运行完整 Agent 运行时
- 用自然语言让 Agent 代为比价、查票等手机操作

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: > **本项目由个人开发维护，不是 DeepSeek 官方发布或背书的项目。**
> L43: 1. **独立运行**：除了调模型 API 那一步联网，其他全部在手机本地。不依赖任何服务器，不能完全网页套壳，没有远程桌面。
> L96: 3. **运行时层**：DSH 进程（`node --require fsShim --require execShim dsh --profile acp …`）收到请求，进入 Agent 循环——读文件、跑工具、调模型。过程中

## 星数曲线

```mermaid
xychart-beta
    title "zmm863-commits/paopaocat-deepseek-harness-mobile 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-21"]
    y-axis "stars" 21 --> 29
    line [22, 23, 24, 27, 26, 27, 28, 28]
```

2026-11-22 22 → 2026-12-21 28（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `71c25a244158` · [字段定义](../../DATASET.md)*
