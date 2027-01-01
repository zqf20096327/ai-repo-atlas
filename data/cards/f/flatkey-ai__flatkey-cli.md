# flatkey-ai/flatkey-cli

⭐ 783 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/flatkey-ai/flatkey-cli) · [官网](https://flatkey.ai/?utm_source=github&utm_medium=repo_homepage&utm_campaign=flatkey_cli) · 组织维护 · 中文 README

**面向媒体团队与 AI Agent 的终端多媒体生成 CLI**

Flatkey 平台的命令行工具，通过统一的 API key 与积分余额调用多个模型生成图像、视频、音频和文本。支持 JSON 输出模式、本地文件保存（-o/--out）、异步任务轮询（--no-wait/--wait-timeout）、模型目录查询与 dry-run，并提供浏览器授权登录与环境变量两种鉴权方式。通过 npm 以全局包分发，支持 macOS/Linux/Windows；部分格式转换在本地调用 FFmpeg，失败时保留原始文件。README 中包含与 Higgsfield、Dreamina/Jimeng 的对比表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 CLI 覆盖图像、视频、音频、文本生成，共享一个 FLATKEY_API_KEY 与积分余额
- Agent 友好的 JSON 模式与可预测 stdout/stderr，支持 --dry-run 与 --output
- 异步任务返回 taskId，支持 --no-wait、--wait-timeout 与失败后按 ID 续传
- 本地 FFmpeg 转换输出格式，图像上传可获取临时签名 URL

## 适用场景

- 在终端或脚本中批量生成图片、视频与音频
- 为 AI Agent 工作流提供可编程的多媒体生成接口
- 用统一积分与 API key 管理多个模型的调用与成本

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: Creative generation from the terminal for media teams and AI agents. Generate images, videos, audio, and text throug
> L10: Flatkey is an AI infrastructure platform with one API key for AI models and tools: images (Nano Banana 3, GPT Image
> L27: - Agent-friendly JSON mode with clean stdout.

## 星数曲线

```mermaid
xychart-beta
    title "flatkey-ai/flatkey-cli 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-25", "2027-01-01"]
    y-axis "stars" 775 --> 874
    line [866, 800, 799, 784, 783, 783]
```

2026-12-03 866 → 2027-01-01 783（-83）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c2d064d4baa5` · [字段定义](../../DATASET.md)*
