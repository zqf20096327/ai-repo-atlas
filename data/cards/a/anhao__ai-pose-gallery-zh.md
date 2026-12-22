# anhao/ai-pose-gallery-zh

⭐ 10,839 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/anhao/ai-pose-gallery-zh) · [官网](https://ai-pose-gallery.anhao.app) · 个人维护 · 中文 README

**中文 AI 角色参考图库与合成工作台，含 ComfyUI 插件**

将三个日文 AI 绘画参考站（姿势/服装/人像）合并镜像并全量中文化：6,162 条元数据配 12,022 张本地图片，支持离线浏览与静态托管。Web 合成台可将人像+服装+姿势组合为参考拼图，通过 5 种图像协议直连生成；同时可作为 ComfyUI 自定义节点插件在画布内选图。MIT 协议仅覆盖代码，不覆盖 img/ 与 data/ 中的图片数据；图库含 18+ 内容且默认开启安全模式，仅限学习创作用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6,162 条中文元数据 + 12,022 张本地图片，支持离线浏览与 Cloudflare Pages/Workers 部署
- 5 种图像协议直连（Gemini/GPT Image/Qwen/Doubao/本地 ComfyUI），IndexedDB 本地保存历史
- ComfyUI 原生插件提供 4 个自定义节点与 6,162 条可视化弹窗选图器
- 提供 9 个 SKILL.md 格式 Agent 技能供 AI Agent 检索参考图

## 适用场景

- 为 AI 绘画挑选姿势、服装、人像参考并组装提示词
- 在 ComfyUI 画布内直接检索中文参考图并接入 ControlNet Depth
- 通过 Web 工作台调用各家云端生图 API 批量生成角色图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L35: 3. **三合一 AI 角色合成工作台（Web Studio）** —— 基于 **React 19 + Tailwind CSS 4 + TypeScript 7 + shadcn/ui + TanStack Router** 
> L38:  - 内置 **5 大 AI 图像协议直连**（Google Gemini、OpenAI GPT Image、阿里云百炼 Qwen、字节火山方舟 Doubao、**本地 ComfyUI**），生成记录通过 **IndexedDB*
> L39: 4. **原生 ComfyUI 自定义节点插件（`custom_nodes`）** —— 本仓库同时是一个即插即用的 ComfyUI 插件！直接 `git clone` 到 `ComfyUI/custom_nodes/` 即可在 

## 星数曲线

```mermaid
xychart-beta
    title "anhao/ai-pose-gallery-zh 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 10507 --> 10869
    line [10537, 10588, 10642, 10700, 10737, 10763, 10793, 10839]
```

2026-12-14 10,537 → 2026-12-22 10,839（+302）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c11bf018ef23` · [字段定义](../../DATASET.md)*
