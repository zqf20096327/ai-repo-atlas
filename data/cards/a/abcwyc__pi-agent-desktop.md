# abcwyc/pi-agent-desktop

⭐ 976 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/abcwyc/pi-agent-desktop) · [官网](https://pi.348580.xyz) · 个人维护

**Pi 编码代理的跨平台桌面客户端，免终端配置直接使用**

将 pi 编码代理封装为 macOS/Windows/Linux 可安装桌面应用：按项目浏览与恢复历史会话，窗口内实时展示思考过程、工具调用、上下文占用与费用，支持从任意消息分叉会话、管理模型与 OAuth/API key、定时任务按 cron 运行、预览代码/diff/PDF 等文件。默认读取 ~/.pi 本地数据目录，桌面包捆绑 Node.js 运行时与 Pi SDK，安装后无需单独启动终端或 Web 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按项目浏览与恢复 Pi 历史会话，支持消息级分叉/独立会话
- 定时任务按小时/天/cron 在应用内运行保存的提示词
- 应用内自升级：完整签名构建，同步 pi/pi-web/pi-agent-desktop 三组件
- 读 ~/.pi 本地数据，模型密钥与会话数据留在本机

## 适用场景

- 不想在终端里跑编码代理，用桌面窗口与代理交互
- 在多个项目间切换并恢复之前的编码会话
- 用定时任务让保存的提示词定期自动运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: `pi-agent-desktop` is a local AI agent desktop app for macOS and Windows. It packages the agent capabilities of pi i
> L12: - Manage models, OAuth/API keys, custom model configuration, skills, and plugins.
> L47: Official releases support Macs (Apple Silicon or Intel) running macOS 11 or later, Windows 10/11 x64, and Linux x64

## 星数曲线

```mermaid
xychart-beta
    title "abcwyc/pi-agent-desktop 星数(近 23 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 918 --> 981
    line [923, 926, 932, 936, 941, 939, 940, 942, 945, 946, 948, 950, 954, 956, 957, 961, 965, 967, 969, 972, 973, 976, 976]
```

2026-11-15 923 → 2026-12-14 976（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `6490d2c0f686` · [字段定义](../../DATASET.md)*
