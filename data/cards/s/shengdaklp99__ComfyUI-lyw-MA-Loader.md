# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 62 · JavaScript · 推送 2026-12-22 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**ComfyUI 用户的可视化 LoRA 加载器：分组管理并从图片导入**

作为 ComfyUI 自定义节点运行的可视化 LoRA 加载器：把 LoRA 编成群组、支持预设与收藏、按行切换加载与调权重，配置随工作流保存。可从出图或工作流 JSON 导入 LoRA 串并做本地文件名匹配，抓取 Civitai 预览图、触发词与推荐权重，扫描画布列出缺失模型并给出候选链接。可选与 Lora Manager 同步。安装为 clone 到 custom_nodes，依赖 ComfyUI 自带 torch/numpy/Pillow。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化 LoRA 列表：分组、拖拽排序、忽略群组、权重滑条与触发词按钮
- LORA 串导入：拖入图片/工作流 JSON 自动填充，含本地近似匹配
- Civitai 信息抓取：SHA256 查询、预览图与触发词落盘、限流自动暂停
- 模型缺失补全与 LoRA 路径重匹配，候选按底模家族过滤

## 适用场景

- 工作流里堆叠多个 LoRA 并分组管理权重
- 看到喜欢的出图，拖进去还原用了哪些 LoRA 和参数
- 换机器后批量找回工作流里失效的 LoRA 路径
- 给本地模型库补全 Civitai 预览图和触发词

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并可选与 Lora Manager 互通。
> L371: ```bash
> L376: 重启 ComfyUI，节点位于 **✨ Magic Assistant → lyw-MA加载器**。

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 51 --> 63
    line [52, 53, 52, 53, 54, 55, 56, 57, 59, 60, 61, 62]
```

2026-11-24 52 → 2026-12-23 62（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `eeeeb739f1db` · [字段定义](../../DATASET.md)*
