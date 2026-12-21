# doodersrage/castcut

⭐ 24 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/doodersrage/castcut) · [官网](https://doodersrage.github.io/castcut/) · 个人维护

**本地优先的 AI 影片制作工作台，基于 ComfyUI 生成与剪辑短片**

运行于自有电脑的开源 filmmaking 工作台，由 ComfyUI 渲染图片与视频片段。核心机制是角色一致性：一次创建角色后，其面容、服装、场所与声音贯穿整部影片。工作流覆盖剧本编写（Fountain 导入或 LLM 从前提生成）、分镜规划、逐镜头渲染选优、时间线剪辑、调色、配音、字幕到导出。完整工具集需 24 GB GPU，桌面端提供 macOS/Windows/Linux 安装包，也可 Docker 或源码运行。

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

- 角色面容、服装、场所与声音跨镜头一致性保持
- 剧本、分镜、镜头渲染与成片剪辑在同一应用内完成
- Runs 服务端渲染队列，关闭页面或重启应用不中断
- 内置时间线剪辑、调色、LUT、配音、字幕与 C2PA 凭证

## 适用场景

- 用 AI 在本地制作角色一致的分镜短片或剧集
- 从剧本前提自动生成整集剧本并逐镜头拍摄
- 对生成的镜头做后期调色、配音、字幕与导出

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L19: Castcut is a free, open-source filmmaking workbench that runs on your own computer, with
> L38: |**Short**|Plan a short as moments. Each becomes a still, then a clip. Give a moment a line and it's spoken, lip-sy
> L126: |**Stills**|Qwen-Image 2.1 Turbo (the default when installed), Qwen-Image-2512 / Qwen-Image-Edit 2511, Qwen-Image 

## 星数曲线

```mermaid
xychart-beta
    title "doodersrage/castcut 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-21"]
    y-axis "stars" 17 --> 25
    line [18, 19, 20, 22, 23, 24, 24]
```

2026-11-22 18 → 2026-12-21 24（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `faeeb1d6c966` · [字段定义](../../DATASET.md)*
