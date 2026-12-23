# paperfoot/seedance-cli

⭐ 27 · Rust · MIT · 推送 2026-11-01 · [GitHub](https://github.com/paperfoot/seedance-cli) · [官网](https://crates.io/crates/seedance) · 个人维护

**终端里调用字节 Seedance 生成 AI 视频的 Rust CLI**

将 BytePlus ModelArk 上的 Seedance 2.0/2.5 视频生成 API 封装为单个静态 Rust 二进制：支持文生视频、图生视频、音视频引用（2.0 起多参考混合，最高 4K/30s），任务从提交到 mp4 落盘一条命令完成，并生成含完整请求参数的 sidecar JSON。面向 agent 与脚本场景设计：管道输出 JSON、语义化退出码、agent-info 能力清单、可部署 SKILL.md 到 Claude/Codex/Gemini。附带 character-sheet、audio-to-video、prep-face、upload 四个辅助工具规避 API 限制。按 API 按秒计费，需自备 BytePlus API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制，管道输出 JSON、TTY 输出进度条、5 类语义退出码
- 参考输入混合编排：图片 0–30、视频 0–10、音频 0–10，prompt 内用 [Image 1] 等占位引用
- 四个辅助工具：多角度角色图、音频包静帧转视频、人脸过滤预处理、tmpfiles.org 上传
- seedance agent-info 输出机器可读能力清单，skill install 可部署到 Claude/Codex/Gemini

## 适用场景

- 在脚本或 agent 工作流里从 prompt 一键生成 mp4
- 用角色参考图在多镜头中保持人物一致
- 为视频生成准备角色图、音频包装与人脸预处理素材

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Generate AI video with text, images, and reference footage. One Rust binary. No MCP server required.**
> L17: Pay-per-second video generation from ByteDance, wrapped in a tool agents can actually drive. JSON on pipe, human-re

## 星数曲线

```mermaid
xychart-beta
    title "paperfoot/seedance-cli 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-24 27 → 2026-12-23 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d559eee5a09d` · [字段定义](../../DATASET.md)*
