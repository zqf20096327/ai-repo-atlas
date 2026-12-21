# canglongfei/Novel2Drama-AMD

⭐ 3 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/canglongfei/Novel2Drama-AMD) · [官网](https://novel2drama-amd-prompts.pages.dev) · 个人维护 · 中文 README

**面向 AMD 用户的小说转短剧本地全自动流水线**

基于 ComfyUI 与本地大模型的「小说 → 短剧」流水线：读取小说 txt，由本地 LLM 拆分为分镜 shots.json，经 ComfyUI 逐镜头生成视频，再拼接、加字幕，可选 TTS 配音、烧字幕与超分。提供 GUI 与命令行两种驱动方式，按 AMD RDNA3 硬件分档（high/mid/low 及 nvidia_infra）配置，深度实测仅覆盖 RX 7900 XT 20G，其余型号为分档兼容且未实机验证。模型权重不随仓库分发，需自行下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 小说 txt → 分镜 JSON → 逐镜头视频 → 成片的三步全自动流程，GUI 与命令行均可驱动
- 支持 LM Studio（1234）与 Ollama（11434）本地 LLM 端点自动探测与启动入口
- RDNA3 硬件分档与 FA/SLA 节点未注册时自动关闭告警
- 长篇小说按 max_chars_per_call 分段切分，避免单次调用超时与 JSON 截断

## 适用场景

- 在 AMD RX 7900 XT 本地环境把小说批量转成短剧成片
- 用本地 LLM 拆分长篇小说分镜并生成带字幕视频
- 为固定男女主形象导入多张角色参考图生成视频

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: > 基于 ComfyUI + MiniMax H3 的「小说 → 短剧」全自动流水线（AMD RDNA3 优化版）。
> L16: 小说 txt → 本地大模型拆成分镜 `shots.json` → ComfyUI 逐镜头生成视频 → 拼接 + 字幕（可选 TTS 配音、烧字幕、超分）→ 成片。
> L28: - **深度实测只有一款：AMD RX 7900 XT 20G（gfx1100）**。其他 7000 系（7900XTX/GRE、7800XT、7700XT、7600 等）为分档兼容，**未完全验证**，不承诺性能。

## 星数曲线

```mermaid
xychart-beta
    title "canglongfei/Novel2Drama-AMD 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5188e0d4a473` · [字段定义](../../DATASET.md)*
