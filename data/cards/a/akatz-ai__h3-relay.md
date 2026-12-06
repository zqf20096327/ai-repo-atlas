# akatz-ai/h3-relay

⭐ 68 · Python · GPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/akatz-ai/h3-relay) · 个人维护

**为 ComfyUI 用户提供 MiniMax H3 分镜视频生成的可控工作流**

H3 Relay 是一组 ComfyUI 自定义节点，将 MiniMax H3 分镜生成拆分为源素材准备、窗口规划、历史管理、掩码转换、组装与审阅等独立节点，并把原生生成与可选的 H3 Ultimate/LTX 2.5 增强及帧插值分开，使用户可在付费精修前审阅镜头。提供分阶段有界内存执行（Run staged），从磁盘清单恢复已接受状态，各阶段使用内容寻址的磁盘记录实现可续跑与缓存失效控制。要求 ComfyUI 0.37.0+，验证环境为 Linux + RTX 4090；FastH3/H3 Ultimate 路径为实验性，Windows GPU 推理未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点化拆分：生成、增强、插值、组装可分别审阅与重跑
- 分阶段有界内存执行，内存需求由单镜头而非镜头数决定
- 磁盘内容寻址缓存：变更仅失效派生产物，输入不变则返回已接受产物
- 包含 Character Swap 与 Person Removal 两个 LoRA 工作流预设

## 适用场景

- 在 ComfyUI 中用 MiniMax H3 生成多镜头连续视频
- 先审阅 480p 原生镜头再决定是否执行增强与插值
- 长序列生成时控制内存占用、失败阶段自动停止排队
- 角色替换或人物移除的短视频自动化处理

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: H3 Relay provides steerable, resumable MiniMax H3 shot generation for ComfyUI.
> L23: These graphs require ComfyUI 0.37.0 or later. The qualified target is commit
> L44: without model weights. It does not replace the separate GPU generation and

## 星数曲线

```mermaid
xychart-beta
    title "akatz-ai/h3-relay 星数(近 15 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-06"]
    y-axis "stars" 33 --> 71
    line [36, 52, 56, 57, 58, 59, 60, 61, 60, 63, 65, 66, 67, 68, 68]
```

2026-11-06 36 → 2026-12-06 68（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a56ea8003b15` · [字段定义](../../DATASET.md)*
