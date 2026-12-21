# sandpies/ComfyUI-Hand-Tie-Clips

⭐ 19 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/sandpies/ComfyUI-Hand-Tie-Clips) · 个人维护

**ComfyUI 节点包：将 MiniMax H3 多次生成串成保持身份的连续视频**

面向 ComfyUI 用户的单节点多镜头工作台：围绕 MiniMax H3 的 ref2va/t2va 生成，把逐个镜头（hop，5–15 秒）按脚本卡串接成一条连续视频，通过 motion_context 隐变量传递或 sand_tie 重叠窗口保持角色身份与画面衔接。提供参考图轨道（最多 9 张带 @tag）、无损缓存与单镜头重投、2 MP 上采样、换装/换头、口型锁定与去涂抹修复等功能；Write 等写作辅助功能需本地 OpenAI 兼容 LLM 服务（16k+ 上下文）。以 git clone 到 custom_nodes 安装，链路本身无 pip 依赖，部分可选功能需额外模型文件与包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- sand_tie 模式将多个重叠窗口 hop 合为一条无接缝连续镜头
- 无损 per-hop 缓存，可单独重投某一镜头而其余走缓存
- 上采样支持 regen2k（LoRA）与 ic（in-context）两种方式
- Write/Editorial 标签可接本地 OpenAI 兼容 LLM 起草脚本与文案

## 适用场景

- 把一段歌曲生成为一条不断行走的长镜头 MV
- 用角色参考图批量生成保持同一人物的多镜头短片
- 对已有视频文件做 H3 上采样放大

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L14: **Multi-shot studio for MiniMax H3, in one ComfyUI node.**
> L62: |**🎬 Script**|**`Simple`** (`chains = 1`): paste a standard 6-field H3 `ref2va` / `t2va` prompt (passed through unt
> L118: |**Write, Standard, Studio lyrics**|A local LLM on any OpenAI-compatible server (LM Studio, llama.cpp, Ollama, Kob

## 星数曲线

```mermaid
xychart-beta
    title "sandpies/ComfyUI-Hand-Tie-Clips 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-06", "2026-12-16", "2026-12-21"]
    y-axis "stars" 11 --> 20
    line [12, 14, 16, 17, 18, 19, 19]
```

2026-11-22 12 → 2026-12-21 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f597741ac4fb` · [字段定义](../../DATASET.md)*
