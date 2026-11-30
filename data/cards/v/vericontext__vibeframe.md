# vericontext/vibeframe

⭐ 186 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/vericontext/vibeframe) · [官网](https://vibeframe.ai) · 组织维护

**给编码 agent 用的视频生成 CLI/MCP：自备厂商 key，硬性花费上限**

VibeFrame 是面向 Claude Code、Codex、Cursor 等 bash 型 agent 的 CLI 与 MCP 服务器，把文字简报转成 storyboard 计划，调用 Seedance、Grok、Runway、Kling、Gemini Omni 等模型生成图像与视频并渲染 MP4。关键机制包括：--dry-run 预估价、--max-cost 硬性花费上限（超限拒绝启动并在运行中持续约束）、每次生成记录为 take（prompt、文件哈希、费用）、失败时返回 JSON 恢复动作。无 provider key 时以本地 Kokoro 旁白+HTML 场景+FFmpeg 零成本运行；生成路径需各厂商 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- --dry-run 预估全流程费用，--max-cost 硬性花费上限，超限输出 JSON 拒绝并给出更便宜的替代命令
- 每次生成保存为 take：prompt、输入输出文件哈希、provider 作业与费用来源
- 角色表机制：角色表一次生成，各场景关键帧从同一角色表编辑，保持跨场景人物一致
- draft/final 两档视频质量分级，草稿便宜出片、保留镜头再以 final 档生成

## 适用场景

- 让编码 agent 从简报生成带费用上限的宣传视频/短片
- 多人格跨场景短片，保持角色形象一致
- 零成本先本地预览工作流，再决定是否接入付费生成
- 以 YAML pipeline 跑可复用、可断点续跑的多步资产生成

## 场景标签

`视频生成` `语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: VibeFrame is a CLI and MCP server for Claude Code, Codex, Cursor, or any bash-capable agent.
> L6: It turns a written brief into a plan, generates the assets with frontier models (Seedance, Grok, Runway, Kling, Gemi
> L108: Without a provider key the pipeline still runs locally for $0, using Kokoro narration, HTML/CSS scenes your agent 

## 星数曲线

```mermaid
xychart-beta
    title "vericontext/vibeframe 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-23", "2026-11-29", "2026-11-30"]
    y-axis "stars" 181 --> 187
    line [182, 183, 184, 182, 185, 186, 185, 186]
```

2026-10-28 182 → 2026-11-30 186（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ec114d7025f0` · [字段定义](../../DATASET.md)*
