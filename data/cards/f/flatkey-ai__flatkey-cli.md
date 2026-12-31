# flatkey-ai/flatkey-cli

⭐ 783 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/flatkey-ai/flatkey-cli) · [官网](https://flatkey.ai/?utm_source=github&utm_medium=repo_homepage&utm_campaign=flatkey_cli) · 组织维护

**面向媒体团队与 AI agent 的多媒体生成 CLI，统一一个 API key**

Flatkey 平台的命令行客户端：通过 npm 安装后用 flatkey login 浏览器授权或环境变量配置 API key，从终端调用图像、视频、音频（TTS/SFX/音乐）与文本生成，按使用扣 Flatkey 信用余额。提供 --json 模式输出结构化结果（kind/model/state/artifacts 等字段）、--dry-run、--no-wait 与轮询参数、本地输出目录编号命名；账号目录决定可用模型，支持按模型家族校验参数。内置模型目录列举与 --pricing 价格查询。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 CLI 与一个 FLATKEY_API_KEY 覆盖图像/视频/音频/文本生成
- Agent 友好的 --json 模式与干净的 stdout，含 state/artifacts 字段
- 浏览器授权登录、环境变量与手动 key 三种认证方式
- 本地格式转换：请求格式不一致时用 FFmpeg 处理并保留原文件

## 适用场景

- 媒体团队从终端批量生成图片与视频并保存到本地目录
- 让 AI agent 通过 JSON 输出编排生成流水线
- 查询账号可用模型的能力与价格后选择模型
- 为生成脚本设置 --no-wait 与轮询超时做异步任务管理

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L8: Creative generation from the terminal for media teams and AI agents. Generate images, videos, audio, and text throug
> L25: - Agent-friendly JSON mode with clean stdout.
> L113: For live image and video generation, the CLI selects a model from your account's catalog that supports the request

## 星数曲线

```mermaid
xychart-beta
    title "flatkey-ai/flatkey-cli 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-31"]
    y-axis "stars" 775 --> 874
    line [866, 800, 799, 784, 783, 783]
```

2026-12-02 866 → 2026-12-31 783（-83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5d499ddee1dc` · [字段定义](../../DATASET.md)*
