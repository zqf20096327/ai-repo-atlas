# akatz-ai/h3-relay

⭐ 76 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/akatz-ai/h3-relay) · 个人维护

**ComfyUI 节点包：MiniMax H3 可控、可续跑的镜头级视频生成工作流**

面向 ComfyUI 的自定义节点包，将 MiniMax H3 镜头生成拆分为源素材准备、窗口规划、历史管理、掩码转换、组装与审阅等独立节点，模型加载、采样、VAE 编解码与视频保存仍由 ComfyUI 原生节点完成。生成与后期（H3 Ultimate/LTX 2× 增强、RIFE 插帧）分离，用户可先审阅 480p 原始镜头再执行付费的增强步骤。采用分阶段有界内存执行、磁盘内容寻址缓存与完整性校验清单；Ultimate 增强需外部 Comfyui-MMH3-UltimateUpscale 节点包，FastH3 路径为实验性且仅在 Linux/RTX 4090 上验证。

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

- 分阶段执行（Run staged · bounded RAM）：按镜头排队任务，内存占用有界且失败即停止序列
- 生成与增强分离：原始 480p H3 镜头可审阅、重掷后再加载 LTX/插帧
- 磁盘内容寻址缓存与完整性校验，未变更输入直接返回已接受产物
- 提供 Character Swap 与 Person Removal 专用工作流（含 LoRA 与 SAM 跟踪）

## 适用场景

- 在 ComfyUI 中生成多镜头长序列视频并逐镜头审阅
- 对已生成镜头做 2× 超分增强与 RIFE 插帧精修
- 角色替换或移除画面人物的镜头级视频编辑

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: H3 Relay provides steerable, resumable MiniMax H3 shot generation for ComfyUI.
> L11: mask conversion, assembly and durable review as separate nodes. ComfyUI's

## 星数曲线

```mermaid
xychart-beta
    title "akatz-ai/h3-relay 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 64 --> 77
    line [65, 66, 67, 68, 70, 72, 74, 75, 76, 76]
```

2026-11-27 65 → 2026-12-26 76（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `02d511647ede` · [字段定义](../../DATASET.md)*
