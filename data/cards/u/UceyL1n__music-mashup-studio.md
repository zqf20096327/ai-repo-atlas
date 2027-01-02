# UceyL1n/music-mashup-studio

⭐ 5 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/UceyL1n/music-mashup-studio) · [官网](https://soundcloud.com/uceyl1n/sets/antigravity-mashup-evolution) · 个人维护 · 中文 README

**给 AI 编码 Agent 用的确定性音乐 Mashup 制作技能与 DSP 工具包**

以 Agent Skill 形式交付的音乐 Mashup 与 DJ Extended Mix 制作工作流：一套 SKILL.md 规则（4 条固定准则、7 阶段制作流程）加 5 个独立 Python 脚本，覆盖环境检查、FP32 音轨分离（BS-Roformer-1297）、12 半音和声移调扫描、48 kHz 工棚级 DSP 工具库与 EBU R128 质检门控。所有处理为确定性的 Python+DSP 代码，不使用黑盒生成式音频，100% 本地运行。安装方式为克隆仓库后复制到 Antigravity/Claude Code/Cursor 等 Agent 的技能目录，另需自建 Python 3.10–3.12 虚拟环境并安装 ffmpeg、rubberband-r3 等 CLI 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 5 个独立 Python 脚本：环境检查、音轨分离、移调扫描、DSP 工具库、EBU R128 质检
- 分离模型（BS-Roformer-1297、HTDemucs-FT，约 2–4 GB）首次运行时从 GitHub Releases/Hugging Face 自动下载并缓存
- 支持 .wav/.mp3/.m4a/.aac/.webm 读取，65–180 BPM 检测与低音加权调性分析
- 跨平台安装路径表覆盖 Antigravity、Claude Code、Cursor/Codex/Open Skills

## 适用场景

- 把两首歌曲融合为一首带 16 小节 DJ 前奏/尾奏的 Mashup
- 从连续 DJ Set 录音中提取未发布 ID 并制成可混音的 Extended 版本
- 对已有 Mashup 做逐项缺陷诊断与确定性修复（人声渗漏、True Peak 超标等）
- 批量分析曲库以发现和声匹配的对曲组合

## 场景标签

 · 领域:音乐/音频制作工具

## 证据(README 行号)

> L5: **Deterministic, studio-grade music mashup & DJ Extended Mix production workflow for AI coding agents.**
> L20: **`music-mashup-studio`** turns an AI agent (Antigravity, Claude Code, Cursor, Codex, etc.) into a disciplined, ear
> L24: - **Ready-to-run cross-platform toolkit** — Ships with 5 standalone Python scripts (`scripts/`) for environment che

## 星数曲线

```mermaid
xychart-beta
    title "UceyL1n/music-mashup-studio 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-26 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `0f5e453815b4` · [字段定义](../../DATASET.md)*
