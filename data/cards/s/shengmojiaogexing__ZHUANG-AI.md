# shengmojiaogexing/ZHUANG-AI

⭐ 3 · JavaScript · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/shengmojiaogexing/ZHUANG-AI) · [官网](https://www.zero-ai.cloud/) · 个人维护

**给 Photoshop 用户接入多渠道 AI 生图的 UXP 修图面板**

以 Adobe UXP 插件形式运行的 Photoshop AI 修图面板，将选区抓取、提示词预设、云端多渠道生图与本地 ComfyUI 直连、结果回贴对齐收进同一工作流：内置 23 个分类共 68 条修图预设，支持 1–8 张并行生图、后台切图、DOM/batchPlay 二次对齐回贴与白色蒙版组；另有可选的幻梦圆环画布悬浮菜单（Windows C#/PowerShell、macOS Swift 三版），经本地回环 WebSocket 与插件双向同步。API Key 与历史图均存本机，插件零构建。宿主要求 Photoshop 26.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 大云端生图渠道 + OpenAI 兼容端点，各渠道 Key/URL 独立配置
- 选区抓取→生图→二次精确对齐回贴→同名图层组+白色蒙版的全链路
- 23 分类 68 条预设，幻梦圆环经 ws://127.0.0.1:8799 实时联动
- 本机/局域网 ComfyUI 直连，自动读取 workflows 并转 API 格式

## 适用场景

- 在 PS 内做人像精修、局部重绘而不用切网页出图
- 用预设与画布圆环菜单快速填词生图
- 接入本地 ComfyUI 工作流并把结果精确回贴到原图层
- 多渠道并行出图后挑选回贴并局部擦除融合

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **面向 Adobe Photoshop 的原生 UXP AI 修图工作台与画布悬浮预设圆环菜单，以 GPL-3.0 开源。**
> L7: 打通「选区智能抓取 → 68 条修图预设 / 提示词 → 多渠道并行生图 & 本地 ComfyUI → 精确对齐回贴 + 融合校色 + 白色蒙版组」全流程；
> L57: |🌐 **7 大云端渠道 + 自定义模型名**|原生接入 **GRS（17 个图片模型）、Google AI Studio、xAI、火山方舟 SeeDream、Vertex AI、OpenAI 兼容、New API 中转**；各渠

## 星数曲线

```mermaid
xychart-beta
    title "shengmojiaogexing/ZHUANG-AI 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0b9473b2bda0` · [字段定义](../../DATASET.md)*
