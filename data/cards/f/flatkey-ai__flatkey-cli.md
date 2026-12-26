# flatkey-ai/flatkey-cli

⭐ 783 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/flatkey-ai/flatkey-cli) · [官网](https://flatkey.ai/?utm_source=github&utm_medium=repo_homepage&utm_campaign=flatkey_cli) · 组织维护 · 中文 README

**面向媒体团队与 AI Agent 的多模态生成 CLI，统一信用额度**

通过 npm 分发的终端工具，用单一 FLATKEY_API_KEY 和统一信用余额调用 Flatkey 路由，执行图像、视频、音频（TTS/音效/音乐）与文本生成，并提供额度查询、状态检查与模型目录发现。面向媒体团队的可重复生成流水线与脚本化测试场景，内置 Agent 协议：JSON 输出、--dry-run 离线预览、本地输出路径控制、异步任务续传（taskId 查询/下载）。生成需联网调用 Flatkey 云端路由，非本地运行模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 CLI 覆盖图像、视频、TTS、音效、音乐、文本生成与模型发现
- Agent 协议：--json 机器可读输出、--dry-run 离线预览、clean stdout
- 异步视频任务：--no-wait 返回 taskId，可查询并下载结果
- 视频 copy 功能基于 Depth Anything V2 深度参考重建 5-15 秒视频

## 适用场景

- 媒体团队为 Agent 工作流批量生成图像和视频素材
- 脚本中按需调用 TTS、音效与背景音乐生成
- 成本敏感的多模型生成测试，按用量付费无订阅

## 场景标签

`图像生成` `视频生成` `语音合成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L8: Creative generation from the terminal for media teams and AI agents. Generate images, videos, audio, and text throug
> L301: `models`, `credits`, `status` and generation calls all use the Flatkey router. Login, temporary uploads and the pu
> L305: Use this when wiring Flatkey into Codex, Claude Code, Cursor, or other agents:

## 星数曲线

```mermaid
xychart-beta
    title "flatkey-ai/flatkey-cli 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 775 --> 874
    line [866, 800, 799, 784, 783, 783]
```

2026-11-27 866 → 2026-12-26 783（-83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `df67b814cb1e` · [字段定义](../../DATASET.md)*
