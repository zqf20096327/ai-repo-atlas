# yasakani-dev/yasakani

⭐ 183 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/yasakani-dev/yasakani) · 组织维护

**单卡 Windows/Linux PC 上本地运行 Qwen/Gemma 系列模型的推理引擎**

YASAKANI 是本地 LLM 推理引擎，支持在单张 NVIDIA RTX GPU 的 Windows/Linux PC 上运行 Qwen3.8-27B、Qwen4-35B-A3B，以及实验性支持 Inkling-2 Mini 和 Gemma 4 31B。提供零终端浏览器向导安装、浏览器内聊天/分支对话/文件附件/代码编辑，并通过 OpenAI 兼容 API（127.0.0.1:8765/v1）接入 Cursor、Cline 等工具。机制上采用 4-bit RotG4 KV 缓存、.yskn 分级量化包（32/24/16/12 GB 档）、2-GPU TP=2 张量并行、DFlash2 投机查找。开发者在 RTX 5090 上实测，物理 RTX 30/40 卡未经开发者测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 供 Cursor/Cline/Claude Code 等工具接入
- 浏览器向导安装与离线聊天界面（分支对话、文件附件、诊断）
- 4-bit RotG4 KV 缓存与 32/24/16/12 GB 四档量化包
- 2-GPU TP=2 张量并行与 2×V100 支持

## 适用场景

- 在本地 RTX GPU 上离线运行 Qwen3.8-27B 等模型对话
- 给本地代码工具接一个 OpenAI 兼容的本地模型端点
- 用双显卡分摊 27B 级模型的显存压力

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: YASAKANI is a fast local inference engine that runs **Qwen3.8-27B** and **Qwen4-35B-A3B** (plus experimentally **Ink
> L19:  * **Qwen4-35B-A3B Day-0 Support (`yskn_qwen4.dll`, RTX 30 / 40 / 50 multi-arch)**: Adds a dedicated CUDA engine (`
> L22:  * **Full AMD Radeon RDNA 3 / RDNA 4 Engine Build (`-DYSKN_HIP=ON`)**: Promotes AMD support from standalone kernels

## 星数曲线

```mermaid
xychart-beta
    title "yasakani-dev/yasakani 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 165 --> 184
    line [166, 180, 183]
```

2026-12-05 166 → 2026-12-07 183（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4b092a316524` · [字段定义](../../DATASET.md)*
