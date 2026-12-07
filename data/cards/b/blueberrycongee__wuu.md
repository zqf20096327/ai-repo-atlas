# blueberrycongee/wuu

⭐ 65 · Go · MIT · 推送 2026-12-01 · [GitHub](https://github.com/blueberrycongee/wuu) · 个人维护 · 中文 README

**本地运行的 BYOK AI 编码代理桌面应用，含 CLI 与多代理编排**

用 Go 编写的开源 AI 编码代理：用户指定一个项目文件夹并描述任务，代理读取代码、运行命令、编辑文件，会话逐步展示每个动作，Review 面板显示磁盘上的实际 Git diff。支持接入多家模型服务或复用已有编码代理作为引擎；提供权限模式（Read-only/Standard/Unconfined），macOS Seatbelt 沙箱中运行命令，可在 Docker/SSH/Modal 等环境中执行工具。桌面预览版仅支持 Apple silicon Mac，CLI 需安装 Go 后从源码构建。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面应用提供会话、文件预览、终端、浏览器与 Git diff 并排视图
- 支持插件、技能、MCP 服务器、hooks 与官方 TypeScript SDK 扩展
- Computer Use 通过 Accessibility 与原生输入操作 macOS 应用
- 提供可脚本化的 wuu exec CLI，输出 JSONL，支持会话控制

## 适用场景

- 让代理在本地项目里执行编码任务，并在 Review 面板核对实际改动
- 以只读模式让代理调研代码库并解释测试运行方式
- 将代理工具运行在 Docker 或远程沙箱中处理项目
- 通过脚本调用 wuu exec 批量执行编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: Point wuu at a folder, describe the task, and let an agent read the code, run commands and edit files. The conversa
> L48: Connect OpenAI, Anthropic, DeepSeek, xAI, Kimi, Z.AI, MiniMax or Alibaba Cloud Model Studio with an API key. Gatewa
> L105: The desktop app includes its own core. To use wuu from a terminal or script as well, install the Go version listed

## 星数曲线

```mermaid
xychart-beta
    title "blueberrycongee/wuu 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-18", "2026-11-19", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 60 --> 67
    line [61, 63, 64, 65, 66, 65, 65]
```

2026-11-07 61 → 2026-12-07 65（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `117abfff5897` · [字段定义](../../DATASET.md)*
