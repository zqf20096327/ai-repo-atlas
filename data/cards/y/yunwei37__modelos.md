# yunwei37/modelos

⭐ 95 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/yunwei37/modelos) · 个人维护

**裸金属 LLM 推理/训练操作系统：开机即以 HTTP 服务模型**

用 Rust 编写、面向模型的操作系统，无进程、用户空间与文件系统，内核直接管理模型权重、KV 缓存、专家与 GPU 程序，并从 ring 0 驱动 GPU，复用生产二进制中的 GPU kernel（cuBLAS 等），在单一内核上完成 tokenization、批处理与 HTTP/SSE 响应。面向拥有 GPU 裸机或 KVM 直通环境的用户。当前推理可完整服务列出的 Qwen 系列模型，训练的前向/反向步骤仍在开发中；构建需固定版本的工具链、固件与权重等本地输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 从 ring 0 直接驱动 GPU，开机即通过 HTTP/SSE 服务模型
- 以 Objects/Steps/Image 等抽象替代页表、进程与调度器等通用 OS 概念
- 机器级 VRAM/RAM 预算，多模型共卡、闲置模型驻留 RAM 并可快速唤醒
- 附带基准场景与评测工具，结果带可复现的任务 ID

## 适用场景

- 在裸机或 GPU 直通的虚拟机上直接启动模型服务
- 在单张 32GB 显卡上运行长上下文的 27B 模型
- 在同一 GPU 上并行服务多个模型并按需分配显存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: ModelOS is an operating system built for models, written in Rust. It has no
> L10: unchanged from production binaries (cuBLAS, Strata, SGLang), and answers
> L122: - **Inference** serves complete HTTP/SSE requests for every model above, one

## 星数曲线

```mermaid
xychart-beta
    title "yunwei37/modelos 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 57 --> 98
    line [60, 75, 92, 95, 95]
```

2026-11-30 60 → 2026-12-05 95（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c38ebb56fff7` · [字段定义](../../DATASET.md)*
