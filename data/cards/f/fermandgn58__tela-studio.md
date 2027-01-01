# fermandgn58/tela-studio

⭐ 4 · HTML · MIT · 推送 2026-12-10 · [GitHub](https://github.com/fermandgn58/tela-studio) · 个人维护

**为 tela / MiniMax H3 视频生成提供零额外显存占用的 Web 工作台**

面向 sfumato-ai/tela 与 MiniMax H3 视频生成的 Web 工作台，由 Python 标准库 http.server 与单个 index.html 构成，运行时不额外占用 GPU 显存。功能包括：零拷贝复用 ComfyUI 模型目录、checkpoint/LoRA 自动打标、终端实时预览解码为浏览器图像、渲染队列与多变体批量、通过本地 llama-server 将短想法扩写为 H3 结构化提示词、VLC 风格画廊恢复参数与拼接片段。需已安装 tela 二进制，UI 支持 EN/TR 双语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Python 标准库 + 单 HTML 文件实现，UI 不消耗额外 VRAM
- 零拷贝发现并复用已有 ComfyUI 模型与 LoRA 文件
- 解码 tela 终端实时预览，提供 s/step 遥测与渲染队列
- 本地 GGUF + Vision mmproj 自动扩写 MiniMax H3 提示词

## 适用场景

- 为本地 tela 视频渲染提供浏览器端队列与参数管理
- 在不额外占用 GPU 显存的前提下操作生成流程
- 用本地 LLM 把简短想法扩写为 H3 视频 prompt
- 在画廊中恢复生成参数或从最后一帧继续生成

## 场景标签

`视频生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A **zero-dependency, zero-VRAM-overhead** web studio for `sfumato-ai/tela` and MiniMax H3 video generation.
> L11: - **0 MB Extra VRAM:** Runs on Python's standard library (`http.server`) and a single `index.html`. Every megabyte 
> L16: - **Auto H3 Prompt (Local GGUF + Vision `mmproj`):** Expands short ideas and reference images into structured MiniM

## 星数曲线

```mermaid
xychart-beta
    title "fermandgn58/tela-studio 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4960ec893353` · [字段定义](../../DATASET.md)*
