# michikora/ComfyUI-Autocomplete-Plus-Plus

⭐ 19 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/michikora/ComfyUI-Autocomplete-Plus-Plus) · 个人维护

**ComfyUI 提示词输入辅助扩展：补全、格式化与动态展开**

作为 ComfyUI 的 custom node 扩展运行，为文本输入框提供 Danbooru/e621 标签实时搜索与补全、LoRA/embedding 建议及预览缩略图、wildcard 文件导航；支持动态提示词与 wildcard 展开，可跟随生成种子、顺序循环或多轮采样保持选项一致；提供失焦自动格式化、标签权重增减与换位等快捷键，以及标签使用频率记录与收藏。通过 ComfyUI-Manager 或手动 clone 安装，同时兼容 Node 2.0 与 LiteGraph 界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 Danbooru/e621 标签、别名与翻译的实时搜索，含分类颜色与过滤器语法
- 动态提示词与 wildcard 展开支持 Follow Seed、Sequential、Keep Last Choice 模式
- Ctrl+方向键调整标签/LoRA 权重、Alt+方向键换位、自动闭合花括号
- 可选联动 ComfyUI-Lora-Manager 提供 trigger words 与 LoRA 详情视图

## 适用场景

- 在 ComfyUI 写提示词时快速检索并插入标签与 LoRA 语法
- 用 wildcard 与动态提示词批量生成多样化的提示组合
- 多轮采样（Hires.fix/ADetailer）时保持同一组 wildcard 选择
- 整理与规范化已写好的提示词文本

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: Tag autocomplete, prompt formatting, and dynamic prompt expansion extension for ComfyUI.
> L11: **Autocomplete++** provides tag autocomplete, LoRA/embedding suggestions, dynamic prompt and wildcard expansion, au
> L13: This project is built upon and refactored from ComfyUI-Autocomplete-Plus by newtextdoc1111.

## 星数曲线

```mermaid
xychart-beta
    title "michikora/ComfyUI-Autocomplete-Plus-Plus 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-12-02 17 → 2027-01-01 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ebd3d86c3d58` · [字段定义](../../DATASET.md)*
