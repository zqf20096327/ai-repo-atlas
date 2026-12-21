# shengdaklp99/ComfyUI-lyw-MA-Loader

⭐ 61 · JavaScript · 推送 2026-12-20 · [GitHub](https://github.com/shengdaklp99/ComfyUI-lyw-MA-Loader) · 个人维护 · 中文 README

**给 ComfyUI 用户的可视化 LoRA 加载与管理节点**

ComfyUI 自定义节点，提供可视化 LoRA 列表：按行控制启用、滑条调权重、编组/排序/忽略，管理预设与收藏，从出图或工作流 JSON 导入 LoRA 串，抓取 Civitai 预览图与触发词，扫描画布列出缺失模型并给出候选链接，支持换机后按文件名重匹配路径，可选与 Lora Manager 互通同步数据。安装方式为 clone 到 custom_nodes，依赖 ComfyUI 自带 torch/numpy/Pillow。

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

- 从 PNG/WebP/JPG 或工作流 JSON 自动解析 LoRA 串（含 WeiLin 堆与脏元数据）
- Civitai 信息抓取：SHA256 查询、限流自动暂停、结果缓存到模型同目录
- 模型缺失补全：按底模家族过滤候选，100% 同名可一键修复引用
- 链式输出：整条链仅末端节点应用 LoRA，模型只打一次补丁

## 适用场景

- 把出图里的 LoRA 组合一键还原到当前工作流
- 按文件夹和预设组织几十个 LoRA 并保存权重与触发词
- 换机器后找回工作流里失效的 LoRA 路径
- 批量补全本地模型的 Civitai 预览与触发词

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI 的独立可视化 LoRA 加载器：把 LoRA 编成群组、管理预设与收藏、抓取 Civitai 预览图与触发词，并可选与 Lora Manager 互通。
> L315: 安装了 Lora Manager 时，复用它的 sidecar 格式和下载接口，两边显示的预览、标题、触发词保持一致；这里写进去的东西（包括基础模型和备注）会**立即推送**给它，不用再等它重扫。未安装则回退到插件自身的爬取，同

## 星数曲线

```mermaid
xychart-beta
    title "shengdaklp99/ComfyUI-lyw-MA-Loader 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21"]
    y-axis "stars" 50 --> 62
    line [51, 52, 53, 52, 53, 54, 55, 56, 57, 59, 60, 61]
```

2026-11-22 51 → 2026-12-21 61（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2b8475a038f9` · [字段定义](../../DATASET.md)*
