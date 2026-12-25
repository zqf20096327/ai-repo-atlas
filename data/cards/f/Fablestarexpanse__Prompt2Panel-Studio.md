# Fablestarexpanse/Prompt2Panel-Studio

⭐ 7 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Fablestarexpanse/Prompt2Panel-Studio) · [官网](https://github.com/Fablestarexpanse/Prompt2Panel-Studio/wiki) · 个人维护

**连接自有 ComfyUI 的 Windows 漫画制作桌面应用**

Rust（Dioxus）编写的 Windows 桌面应用，将剧本转为分镜页并向自有 ComfyUI 请求生成画面，随后提供分镜排版、局部重绘/扩展/锐化、气球与文字标注，最终导出 EPUB、CBZ、PDF 或图片文件夹。角色卡与参考图管理、风格工作流试验（含 LoRA）贯穿全流程；剧本可导入、本地模型（LM Studio/Ollama/llama.cpp）或外部 LLM 生成。无安装包，从源码构建运行，仅支持 Windows，依赖本机 ComfyUI 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分页标签工作流：剧本→角色→排版→生成→编辑→标注→导出
- Edit 标签对局部区域重绘/移除/扩展/锐化并保留图层
- 随应用提供 3 个 ComfyUI 自定义节点及示例工作流
- Assistant 按步骤推进创作，每步需手动确认执行

## 适用场景

- 用自己部署的 ComfyUI 模型和 LoRA 生成漫画画面
- 制作并导出 EPUB/CBZ/PDF 格式的漫画书
- 让本地 LLM 按步骤辅助修改剧本与分镜

## 场景标签

`图像生成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Prompt2Panel is a Windows desktop app for making comics with ComfyUI: a script becomes pages of panels, the panels g
> L42: - **Edit**: redraw, remove, extend or sharpen part of a render, or several areas at once, with whichever model your
> L58: Prompt2Panel draws with your own ComfyUI, at `http://127.0.0.1:8188` unless you set another address in Settings.

## 星数曲线

```mermaid
xychart-beta
    title "Fablestarexpanse/Prompt2Panel-Studio 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-18 6 → 2026-12-25 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `37ae369d0bad` · [字段定义](../../DATASET.md)*
