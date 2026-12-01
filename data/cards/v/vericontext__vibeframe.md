# vericontext/vibeframe

⭐ 186 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/vericontext/vibeframe) · [官网](https://vibeframe.ai) · 组织维护

**让编程 Agent 以自有 API Key 生成视频的 CLI/MCP 工具，带硬性花费上限**

面向 Claude Code、Codex、Cursor 等能执行 bash 的编程 Agent 的 CLI 与 MCP 服务器：将文字简报转为分镜计划，调用 Seedance、Grok、Runway、Kling、Gemini Omni 等生成图像与视频，并渲染为 MP4。关键机制：--dry-run 预估成本、--max-cost 硬性花费上限（超出即拒绝启动并返回可执行的恢复动作）、每次付费生成记录为 take（提示词、参数、文件哈希、费用）、draft/final 两级出稿策略、角色表保持跨镜头角色一致。无 Key 时可用 Kokoro 旁白与本地 FFmpeg 路径零成本运行；生成路径需各服务商 Key。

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

- 付费前 --dry-run 定价，--max-cost 上限在运行中持续生效
- 每次生成保存为 take：提示词、输入输出哈希、服务商账单与费用来源
- draft/final 双级出稿：草稿廉价批量生成，保留镜头再以 final 档生成
- 角色表机制：角色表生成一次，各场景关键帧从其编辑以保持一致

## 适用场景

- 让编程 Agent 在预算上限内生成宣传片或演示视频
- 长片分镜工作流：先廉价草稿、逐镜评审、再按 beat 精修
- 用自有 API Key 追踪每次视频生成的费用与产物溯源

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: **Let your coding agent generate real video, on your own provider keys, under a spend ceiling it cannot cross.**
> L5: VibeFrame is a CLI and MCP server for Claude Code, Codex, Cursor, or any bash-capable agent.
> L108: Use VibeFrame when the job includes paid generation: frontier image and video models, one character across many sc

## 星数曲线

```mermaid
xychart-beta
    title "vericontext/vibeframe 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 181 --> 187
    line [183, 184, 182, 185, 186, 185, 186, 186]
```

2026-10-29 183 → 2026-12-01 186（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `e8e9ca732ae2` · [字段定义](../../DATASET.md)*
