# anneheartrecord/florilegium

⭐ 35 · Shell · MIT · 推送 2026-11-03 · [GitHub](https://github.com/anneheartrecord/florilegium) · 个人维护 · 中文 README

**本地 agent 工作流：把视频/文字稿整理成 Obsidian 中文笔记**

运行时无关的本地 agent workflow：接收 YouTube、B 站、播客等视频链接或文字稿，优先抓取字幕，无字幕时在本机用 faster-whisper/mlx-whisper 转写，再按 SKILL.md 模板整理成中文可读文章存入指定目录（如 Obsidian 知识库）。分三个能力层级按需安装，唯一必需依赖为 Python 3.10+，依赖装入独立 venv；支持 macOS 与 Linux，Windows 暂不支持；写文章步骤由用户所用 agent 的模型完成。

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

- 字幕抓取与本地 Whisper 转写双路径，转写不经云端、无需付费 API
- 适配任何能读 Markdown 指令并调用 shell/Python 脚本的 agent（Claude Code、Codex 等）
- 支持多浏览器 cookie 回退，应对 B 站/YouTube 登录态限制
- 输出统一为中文，事实与推测分开标注立场

## 适用场景

- 把 YouTube/B 站视频内容沉淀进 Obsidian 知识库
- 给没有字幕的播客音频做本地转写并整理成文章
- 批量转写队列管理视频内容剪藏

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L11: 一个运行时无关的本地 agent workflow：给它一个 YouTube、B 站、播客或其他视频链接，也可以直接给文字稿，它会抓字幕或在本机转写音频，再把内容整理成一篇**可直接阅读的中文文章**，存进你指定的目录（比如 Ob
> L87: - **转写在本机完成**：语音转文字不调用任何云端接口，也不需要付费 API。写文章这一步由你所用的 agent 完成，文字稿会发给它背后的模型，这一点取决于你用的 agent。

## 星数曲线

```mermaid
xychart-beta
    title "anneheartrecord/florilegium 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-11 35 → 2026-12-10 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `8bb170ba1503` · [字段定义](../../DATASET.md)*
