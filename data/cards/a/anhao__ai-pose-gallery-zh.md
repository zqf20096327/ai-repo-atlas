# anhao/ai-pose-gallery-zh

⭐ 10,737 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/anhao/ai-pose-gallery-zh) · [官网](https://ai-pose-gallery.anhao.app) · 个人维护 · 中文 README

**AI 绘画创作者的中文角色参考图库与三合一生图合成工作台**

将三个日文 AI 绘画参考站（姿势、服装、人像）合并镜像并全量中文化，收录 6,162 条参考数据与 12,022 张本地图片，支持离线浏览与静态托管。在此基础上提供 React 构建的 Web 合成台：从图库组合人像/服装/姿势生成参考拼图与中文结构化提示词，直连 Gemini、GPT Image、Qwen、Doubao 与本地 ComfyUI 五种生图协议。同仓库兼作 ComfyUI 自定义节点插件（4 个节点）并提供 9 个 Agent 技能。图库含 18+ 素体内容，默认开启安全模式。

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

- 三库合一全中文索引：6,162 条记录、12,022 张本地图片
- Web 合成台直连 5 种生图协议（含本地 ComfyUI），记录存 IndexedDB
- 即插即用 ComfyUI 插件：4 个自定义节点 + 6,162 条中文弹窗选图器
- 9 个 SKILL.md 格式 Agent 技能供 AI Agent 检索参考图

## 适用场景

- 为 AI 绘画角色查找姿势、服装、人像的中文参考素材
- 在合成台组合三张参考图并一键调用云端或本地模型生图
- 在 ComfyUI 画布内直接选图并输出中英文提示词
- 部署到 Cloudflare Pages/Workers 搭建自有镜像站

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: > **姿势库（1,439 张素体白模 + 1,439 张深度图 Depth） + 服装库（3,224 套：ギア写实 1,407 + Shisei 中国历代 57 套/227 视角 + ギア动漫 1,320 + CharaDB 二次
> L38:  - 内置 **5 大 AI 图像协议直连**（Google Gemini、OpenAI GPT Image、阿里云百炼 Qwen、字节火山方舟 Doubao、**本地 ComfyUI**），生成记录通过 **IndexedDB*

## 星数曲线

```mermaid
xychart-beta
    title "anhao/ai-pose-gallery-zh 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 10517 --> 10757
    line [10537, 10588, 10642, 10700, 10737]
```

2026-12-14 10,537 → 2026-12-19 10,737（+200）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `c2dfe4a6d6a1` · [字段定义](../../DATASET.md)*
