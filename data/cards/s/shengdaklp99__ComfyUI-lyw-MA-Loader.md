# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 62 · JavaScript · 推送 2027-01-01 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**ComfyUI 的可视化 LoRA 加载器插件，管理分组预设与信息抓取**

以 ComfyUI 自定义节点形式提供的可视化 LoRA 管理工具：将 LoRA 编组、堆叠、支持权重滑条与逐行启用，预设与收藏随工作流保存；可从出图或工作流 JSON 导入 LoRA 串，按 SHA256 或文件名到 Civitai 抓取预览图与触发词，并提供模型缺失补全、路径重匹配、链式输出等机制。内置 Danbooru/Gelbooru/Civitai/P站多站源画廊节点，可选与 Lora Manager 通过 sidecar 格式互通；未安装该插件时回退到自身的 Civitai 抓取路径。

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

- LoRA 分组/堆叠/预设收藏，权重与触发词随工作流保存
- 从 PNG/WebP/JPG 或工作流 JSON 自动导入 LoRA 串
- 按 SHA256/文件名抓取 Civitai 预览与触发词，缺失项给候选链接
- 内置 Danbooru/Gelbooru/Civitai/P站多站源画廊节点

## 适用场景

- 在 ComfyUI 工作流中可视化管理和切换多组 LoRA
- 拿到别人的出图后还原其中的 LoRA 配置与提示词
- 批量补全本地 LoRA 模型的预览图和触发词信息
- 换机器迁移后找回工作流中失效的 LoRA 路径

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并内置 Danbooru / Gelbooru / Civitai / P站 多站源画廊节点，可选与 Lo
> L364: 安装了 Lora Manager 时，复用它的 sidecar 格式和下载接口，两边显示的预览、标题、触发词保持一致；这里写进去的东西（包括基础模型和备注）会**立即推送**给它，不用再等它重扫。未安装则回退到插件自身的爬取，同
> L387: 只有「启用且不在忽略群组内」的 LoRA 会被序列化进节点数据，停用和忽略的行完全不会送到后端。LoRA 张量按 `(路径, 权重)` 缓存，每次执行后释放未使用的条目，因此反复调权重不会累积占用。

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4cf731ebc779` · [字段定义](../../DATASET.md)*
