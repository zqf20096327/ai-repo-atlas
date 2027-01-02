# wice2261-ux/atelier-board

⭐ 15 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/wice2261-ux/atelier-board) · [官网](https://wice2261-ux.github.io/atelier-board/) · 个人维护 · 中文 README

**AI 绘图提示词的可视化构图与评审画布**

一个浏览器端实时交互画布，把构图、光照、多参考图拼接与迭代改图从纯文字往返转为可视化操作。支持 ComfyUI/A1111/NovelAI 等 PNG 元数据恢复、构图辅助线、色彩提取，并以语义化简报、标注图与原生 .workflow.json 导出。通过 MCP Apps、本地 HTTP+SSE Bridge、DeepSeek Harness 侧栏插件或离线 HTML 与 AI agent 双向同步；界面提供 EN/中文/한국어 三语与 Simple/Pro 视图。可无安装在线使用，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多平台 PNG 元数据恢复（ComfyUI/A1111/NovelAI/EXIF）
- 原生 ComfyUI .workflow.json 导出（零自定义节点依赖）
- 经 MCP Apps / HTTP+SSE / DeepSeek 插件与 agent 双向同步
- FIX/ADD/MOVE/KEEP/DEL 结构化评审循环与词级 Diff

## 适用场景

- 不懂透视与光学术语的创作者用画框和箭头表达构图意图
- 把多张参考图裁剪拼接后再交给 AI 生成
- 对已生成的图做逐区域修改建议与提示词回写
- 为 ComfyUI 区域条件工作流导出原生 workflow

## 场景标签

`图像生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A real-time interactive composition & critique board for AI image prompting.**
> L14: Atelier Board turns framing, lighting, multi-image references, and iterative image edits from vague text back-and-f
> L16: - **For non-art AI creators**: No need to memorize cinematography, perspective, or lighting terminology—draw a few 

## 星数曲线

```mermaid
xychart-beta
    title "wice2261-ux/atelier-board 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 7 --> 16
    line [8, 9, 10, 11, 12, 13, 14, 15, 15]
```

2026-12-06 8 → 2027-01-02 15（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `c142eab1130c` · [字段定义](../../DATASET.md)*
