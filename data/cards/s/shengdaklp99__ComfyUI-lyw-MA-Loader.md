# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 62 · JavaScript · 推送 2027-01-01 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**ComfyUI 的可视化 LoRA 加载与模型管理节点**

作为 ComfyUI 自定义节点运行：将 LoRA 编成群组、管理预设与收藏、以滑条控制模型/CLIP 权重，并把权重、备注、触发词存入工作流。支持从出图或工作流 JSON 导入 LoRA 串，按文件名匹配本地缺失文件并给出 Civitai 候选；抓取 Civitai 预览图与触发词；内置 Danbooru/Gelbooru/Civitai/P站 多站源画廊节点；可选与 Lora Manager 互通同步数据。面向 ComfyUI 图像生成用户，功能通过节点界面与右键菜单操作。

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

- 可视化 LoRA 列表：缩略图、权重滑条、触发词按钮与启用开关，状态随工作流保存
- 拖入图片/工作流导入 LoRA 串，含缺失查找与 Civitai 候选推荐
- 多站源画廊节点支持 Danbooru/Gelbooru/Civitai/P站搜索与分页浏览
- 可选与 Lora Manager 互通，未安装时回退到插件自身抓取

## 适用场景

- 在 ComfyUI 工作流里分组管理大量 LoRA 并调权重
- 拿到别人的出图后解析并还原所用 LoRA 与参数
- 批量补全本地模型的 Civitai 预览图与触发词
- 用画廊节点浏览图站图片并筛选参考

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并内置 Danbooru / Gelbooru / Civitai / P站 多站源画廊节点，可选与 Lo
> L373: 安装了 Lora Manager 时，复用它的 sidecar 格式和下载接口，两边显示的预览、标题、触发词保持一致；这里写进去的东西（包括基础模型和备注）会**立即推送**给它，不用再等它重扫。未安装则回退到插件自身的爬取，同

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-23", "2027-01-02"]
    y-axis "stars" 53 --> 63
    line [54, 55, 56, 57, 59, 60, 61, 62, 62]
```

2026-12-04 54 → 2027-01-02 62（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a1979410d7e2` · [字段定义](../../DATASET.md)*
