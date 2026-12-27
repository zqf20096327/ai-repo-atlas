# NikoDemon80/ComfyUI-H3-Motion-Context

⭐ 1,623 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context) · 个人维护

**ComfyUI 节点包：让 MiniMax H3 视频片段的动作与声音跨剪辑延续**

面向 ComfyUI 用户的 MiniMax H3 视频链式生成扩展包。核心机制是从上一片段的 latent 中直接截取尾帧（不经像素编解码）写入下一片段的 latent 并以零噪声掩码锁定，使动作、速度、方向与音频在剪辑点逐位延续；提供一体化 Nexus 节点与独立节点两种用法，含 Save/Load Latent、Trim、Seam Probe、Chain Upscale、LLM 驱动的 Story 与提示词增强等功能。不修改磁盘与 ComfyUI 代码，启动时校验布局，不满足假设则拒绝运行；需 ComfyUI 0.34.0 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- latent 直取尾帧跨片段传递，避免逐链接的解码-缩放-重编码
- 音频以回溯窗口方式真正续接而非重起一段相似声音
- Nexus 一体化节点覆盖建模、提示、链式生成、放大与成片
- 内置 LLM Story 与本机提示词增强（llama.cpp 或 OpenAI chat API 兼容服务）

## 适用场景

- 把多个 MiniMax H3 片段连成动作和声音连续的长片
- 在不重开工件接缝的情况下把整条链放大到更高分辨率
- 用一个想法让 LLM 生成整条链的分镜提示

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Chain MiniMax H3 clips so motion and sound keep going across the cut.
> L12: - **H3 Motion Context Nexus** is the whole job in one node: models, prompt,
> L23: Requires ComfyUI 0.34.0 or newer, which is where H3 gained arbitrary

## 星数曲线

```mermaid
xychart-beta
    title "NikoDemon80/ComfyUI-H3-Motion-Context 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1375 --> 1628
    line [1396, 1400, 1441, 1451, 1459, 1463, 1472, 1478, 1487, 1498, 1512, 1513, 1515, 1517, 1516, 1520, 1521, 1524, 1526, 1529, 1534, 1537, 1540, 1541, 1544, 1576, 1607]
```

2026-11-28 1,396 → 2026-12-27 1,607（+211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `401c635ab740` · [字段定义](../../DATASET.md)*
