# imtaqin/andropi

⭐ 14 · Dart · BSD-3-Clause · 推送 2026-10-31 · [GitHub](https://github.com/imtaqin/andropi) · [官网](https://andropi.imtaqin.id) · 个人维护

**让 AI 编程 Agent 跑在 Android 手机上写码部署**

AndroPI 将 pi 编程 Agent 移植到 Android，Agent 运行于内置 Node.js 运行时，可在 proot 提供的 Debian/Alpine 容器中读写文件、执行 shell 命令，并部署到 GitHub Pages、Vercel 或自有服务器。应用提供流式对话、HTML 实时预览、文件浏览器与代码编辑器、Git/GitHub 集成、多标签终端与 SSH、MCP 服务器与技能目录、用量与费用追踪等。用户自带模型端点（Anthropic、OpenAI、Gemini、OpenRouter 或任意 OpenAI 兼容端点）。提供 Google Play 与 APK 分发，也可用 Flutter 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 本地运行于内置 Node.js 运行时与 proot Linux 容器
- 任意 OpenAI 兼容端点可作为自定义 provider 接入
- 支持 MCP 服务器、技能目录、计划模式与审批控制
- 每次 Agent 运行提供检查点/撤销

## 适用场景

- 在没有电脑时用手机编写、运行并预览代码
- 把项目部署到 GitHub Pages、Vercel 或自己的服务器
- 通过 Ollama、vLLM 等本地/自托管端点运行编程 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  An AI coding agent that runs on your Android phone.
> L14: AndroPI puts the pi coding agent on Android. The agent runs locally in a
> L16: searches the web, and ships your project to GitHub Pages, Vercel or your own server. You bring the model:

## 星数曲线

```mermaid
xychart-beta
    title "imtaqin/andropi 星数(近 12 点)"
    x-axis ["2026-10-24", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 15
    line [4, 5, 6, 4, 6, 7, 10, 11, 12, 13, 14, 14]
```

2026-10-24 4 → 2027-01-02 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `37da7592e350` · [字段定义](../../DATASET.md)*
