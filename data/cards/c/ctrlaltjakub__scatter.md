# ctrlaltjakub/scatter

⭐ 27 · TypeScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/ctrlaltjakub/scatter) · [官网](https://scatter.study) · 个人维护

**面向学习者的 AI 交互式思维导图知识探索画布**

基于无限画布的知识探索 Web 应用：输入主题生成结构化概览，答案中的术语被标记，点击展开为相连的解释节点；支持图片提问、区域选择问答、PDF/网页等自有来源作答并附引用、逐句事实核查、交互式代码节点、图像生成与编辑。本地优先，项目与 API key 存于浏览器，直连模型提供商，不经应用服务器中转；按主/次/交互/图像角色分配多个模型并设 token 上限以控制成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 术语点击展开为相连节点，物理引擎布局的无限画布
- 自有来源（PDF/网页/图片）作答并附引用与逐句事实核查
- BYOK：浏览器直连 OpenRouter/OpenAI/Anthropic 或本地 Ollama/LM Studio
- 导出 Obsidian Canvas，支持 Google Drive/WebDAV 同步

## 适用场景

- 按主题生成结构化学习导图并逐层展开术语
- 对上传的教材 PDF 和图片提问并核对引用出处
- 在画布上组合文字、媒体与可交互节点做项目式学习

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: Generate a **structured overview**, follow **marked terms** into **connected explanations** and keep every branch on
> L85: |**Model providers**|OpenRouter, OpenAI, Anthropic, or a local server such as Ollama|
> L95: 1. Open the app in a **desktop browser**.

## 星数曲线

```mermaid
xychart-beta
    title "ctrlaltjakub/scatter 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-19"]
    y-axis "stars" 17 --> 28
    line [18, 19, 20, 21, 22, 24, 25, 26, 27, 27]
```

2026-11-20 18 → 2026-12-19 27（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `20d23097fb60` · [字段定义](../../DATASET.md)*
