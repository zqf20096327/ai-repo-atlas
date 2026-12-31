# doodersrage/castcut

⭐ 26 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/doodersrage/castcut) · [官网](https://doodersrage.github.io/castcut/) · 个人维护

**本地优先的 AI 电影制作工作台，保持角色全片一致**

基于 ComfyUI 渲染的本地开源电影制作工作台（Next.js + Tauri 桌面应用）：创建角色一次后贯穿全片保持其脸、服装、场景与声音；支持规划短片刻画或由 LLM 从前提写剧本，逐镜头导演、渲染与挑选最佳 take，内置时间线剪辑、调色、配乐、口型同步、字幕、配音与 ProRes 导出。运行需本机或局域网 ComfyUI，全套工具要求 24 GB 显存 GPU，约 100 GB 磁盘存放模型。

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

- 角色一致性：单次创建的面部、服装、场景与声音贯穿每个 still 与 clip
- 剧本工作流：导入 Fountain 剧本或由 LLM 生成，Runs 在服务器端批量渲染镜头
- 内置剪辑与后期：时间线修剪、调色/LUT、口型同步、配乐生成、字幕与 C2PA Content Credentials
- 提供 macOS/Windows/Linux 桌面安装包与 Docker 部署，LLM 支持内置 llama.cpp/LM Studio/Ollama

## 适用场景

- 在本地批量生成同一角色贯穿全片的短片
- 从剧本前提自动生成剧集分镜并渲染镜头
- 对生成素材做口型同步、配音、调色与字幕后期

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L19: Castcut is a free, open-source filmmaking workbench that runs on your own computer, with
> L38: |**Short**|Plan a short as moments. Each becomes a still, then a clip. Give a moment a line and it's spoken, lip-sy
> L126: |**Stills**|Qwen-Image 2.1 Turbo (the default when installed), Qwen-Image-2512 / Qwen-Image-Edit 2511, Qwen-Image 

## 星数曲线

```mermaid
xychart-beta
    title "doodersrage/castcut 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-23", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 18 --> 28
    line [19, 20, 22, 23, 24, 25, 27, 26, 26]
```

2026-12-02 19 → 2026-12-31 26（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `4d0a3ffe95c9` · [字段定义](../../DATASET.md)*
