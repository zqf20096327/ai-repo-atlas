# flatkey-ai/flatkey-cli

⭐ 783 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/flatkey-ai/flatkey-cli) · [官网](https://flatkey.ai/?utm_source=github&utm_medium=repo_homepage&utm_campaign=flatkey_cli) · 组织维护 · 中文 README

**面向媒体团队与 AI agent 的终端多媒体生成 CLI**

通过 npm 安装的跨平台命令行工具，用统一 API key 和积分余额调用图像、视频、音频（TTS/音效/音乐）与文本生成命令；模型由账户目录路由选择，也可用 --model 指定。提供 agent 友好的 --json 输出、--dry-run、本地文件输出、异步任务续传（taskId 状态查询与下载）以及 --ai 帮助协议供接入 Codex、Claude Code、Cursor 等 agent。视频 copy 功能依赖 CLI 下载的平台运行时做深度处理。按用量计费，需在 Flatkey 控制台创建密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 CLI 覆盖图像、视频、TTS/音效/音乐、文本生成与模型发现
- --json 纯净 stdout、--dry-run、--output 等 agent 协议约定
- 视频任务异步化：--no-wait 返回 taskId，可查询状态并下载结果
- Seedance 2.5 单请求最多 30 张参考图与 10 个参考视频

## 适用场景

- 在脚本或 CI 中批量生成图片与视频素材
- 让 AI agent 通过 JSON 协议调用多媒体生成能力
- 用统一积分余额管理多模型生成的用量与成本
- 基于参考图/视频做首尾帧或运动一致性生成

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L8: Creative generation from the terminal for media teams and AI agents. Generate images, videos, audio, and text throug
> L23: - One CLI for image, video, audio, and text generation.
> L25: - Agent-friendly JSON mode with clean stdout.

## 星数曲线

```mermaid
xychart-beta
    title "flatkey-ai/flatkey-cli 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-29"]
    y-axis "stars" 775 --> 874
    line [866, 800, 799, 784, 783, 783]
```

2026-11-30 866 → 2026-12-29 783（-83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `102888a35e82` · [字段定义](../../DATASET.md)*
