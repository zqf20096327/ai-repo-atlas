# Hearmeman24/Blockflow-Studio

⭐ 46 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Hearmeman24/Blockflow-Studio) · [官网](https://hearmemanai.com/blockflow-studio/) · 个人维护

**本地可视化节点编辑器：用自有 API key 串联 AI 图像/视频生成流水线**

BlockFlow Studio 是一个运行在本地电脑上的可视化流水线编辑应用：以节点块方式串接参考图加载、文本/图像到图像与视频生成、结果查看等步骤，生成文件保存在本地 Artifacts 页面。请求使用用户自有的 Kie 与 PiAPI API key 直连付费；也可在用户自己的 RunPod pod 上运行标注过的 ComfyUI 工作流，运行前检查 pod、模型与 LoRA 是否齐备。提供 MCP server，AI agent 可通过它生成并受费用上限约束。作者声明其为 beta，多数 provider 路径仅对 mock 测试过；beta 仅在 macOS 上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六种生成块：Text to Image、Image to Image、Text to Video、Image to Video、Omni Reference to Video、Character Swap
- Remote ComfyUI 块在自有 RunPod pod 上运行标注过的 ComfyUI 工作流并显示实时进度
- 运行前成本预估、生成后实际费用与各 provider 余额展示
- MCP server 使 AI agent 可生成，支持 max_cost_usd 等费用上限与按小时/天/月预算

## 适用场景

- 用自有 API key 在本地节点编辑器中串联图像与视频生成模型
- 在 RunPod 上跑自己的 ComfyUI 工作流并与其他生成块链接
- 让编码/对话 agent 通过 MCP 调用同一应用的生成能力并控费

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: Open source visual pipelines for AI image and video generation, with your own API keys.
> L42: BlockFlow Studio is a local app for chaining blocks that load references,

## 星数曲线

```mermaid
xychart-beta
    title "Hearmeman24/Blockflow-Studio 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 42 --> 47
    line [43, 44, 45, 46, 46]
```

2026-12-21 43 → 2027-01-01 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f78c6f18d62e` · [字段定义](../../DATASET.md)*
