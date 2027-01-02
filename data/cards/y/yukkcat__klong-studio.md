# yukkcat/klong-studio

⭐ 33 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yukkcat/klong-studio) · [官网](https://studio.klong.lat) · 个人维护 · 中文 README

**面向创作者的多智能体对话+AI生图+AI视频一体化工作台**

基于 Vue 3.5 与 Python 3.10+ 的开源创作工作台，采用 BYOK 模式接入用户自有 API 密钥。核心模块包括：可桥接本机 Codex / Claude Code / Antigravity 的多智能体对话台、覆盖多家图像与视频模型协议的生成工作台、含 1,742 条开源提示词的画廊，以及可作为 Agent Skill 挂载给 AI 助手的 skills/klong-image 命令行脚本。提供 Docker 一键部署脚本、docker-compose 单文件启动与在线演示站点；本地 CLI 联动模式仅限 127.0.0.1 本机使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议 BYOK：图像/对话/视频协议可独立选择并自动回退
- 自动发现并直连本机 Codex、Claude Code、Google Antigravity
- 内置 1,742 条开源提示词卡片，支持检索与一键带入创作
- 内置 skills/klong-image 可挂载为 Agent Skill 并支持命令行直调

## 适用场景

- 在一个工作台里切换多个 Agent CLI 进行对话与识图分析
- 用自己的 API 密钥统一调用多家图像与视频生成模型
- 把生图/生视频能力以 Skill 形式挂载给编程 AI 助手
- 从提示词画廊检索模板并一键带入生图台创作

## 场景标签

`多智能体` `提示工程` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向创作者与开发者的开源 AI 多智能体 + 全系图像生成 + 全系视频生成 + 提示词库一体化工作台 &amp; Agent Skills。
> L20: |🔌|多协议 BYOK|自由接入任意厂商或中转 API：支持独立选择**图像协议**（默认 `/v1/images/tasks` 异步优先 + OpenAI Images / Gemini `/v1beta` / Chat / R
> L21: |🤖|多智能体工作台|内置联网「小恐龙 Agent」（原生支持**识图与识视频** MP4/YouTube 分镜拆解），本地或网页桥接模式自动发现并直连本机 **Codex**、**Claude Code**、**Google A

## 星数曲线

```mermaid
xychart-beta
    title "yukkcat/klong-studio 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 34
    line [21, 26, 27, 28, 29, 30, 32, 33, 33]
```

2026-12-09 21 → 2027-01-02 33（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4d38392e007d` · [字段定义](../../DATASET.md)*
