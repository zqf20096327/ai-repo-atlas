# doodersrage/castcut

⭐ 27 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/doodersrage/castcut) · [官网](https://doodersrage.github.io/castcut/) · 个人维护

**本地优先的 AI 电影制作工作台，基于 ComfyUI 保持角色一致性**

运行在本地电脑上的开源电影制作工作台，由 ComfyUI 渲染图像与视频片段。角色创建一次后贯穿全片保持面孔、服装、场景与声音一致；支持剧本撰写与导入、逐镜头导演与多条渲染择优、时间线剪辑、配音、字幕与成片导出。需 24GB GPU 的 ComfyUI 环境，约 100GB 磁盘存放通用模型；图像与片段导出前经视觉模型检查。项目前身为 Prompt Studio。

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

- 角色一致性：面孔、服装、场景与声音贯穿全片
- Runs 服务端渲染与自动择优，失败镜头重做
- 内置时间线剪辑、调色、LUT、字幕、配音与 Rec.709 导出
- 内置 llama.cpp 或外接 LM Studio/Ollama 作为语言与视觉模型

## 适用场景

- 用本地 GPU 制作保持角色一致的短片
- 从剧本前提生成半小时剧集并逐场景渲染
- 对 AI 生成的镜头做剪辑、配音、字幕与成片导出

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L19: Castcut is a free, open-source filmmaking workbench that runs on your own computer, with
> L20: ComfyUI rendering the pictures and clips. Create a
> L127: |**Stills**|Qwen-Image 2.1 Turbo (the default when installed), Qwen-Image-2512 / Qwen-Image-Edit 2511, Qwen-Image 

## 星数曲线

```mermaid
xychart-beta
    title "doodersrage/castcut 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 21 --> 28
    line [22, 23, 24, 25, 27, 26, 27, 27]
```

2026-12-04 22 → 2027-01-02 27（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `1c805bad3806` · [字段定义](../../DATASET.md)*
