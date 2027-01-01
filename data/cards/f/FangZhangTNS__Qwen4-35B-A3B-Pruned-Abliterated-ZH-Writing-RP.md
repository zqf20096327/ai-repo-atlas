# FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP

⭐ 6 · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP) · [官网](https://huggingface.co/collections/FangZhangTNS/qwen4-35b-a3b-pruned-writing-and-rp-16g-24g-32g8g-6b1de9b398d9f84219c4c726) · 个人维护 · 中文 README

**面向 16–32G 内存+8G 显存家用主机的中文写作/角色扮演剪枝模型权重**

基于 Qwen4-35B-A3B abliterated 版派生的 GGUF 权重发布：每层专家从 256 个裁剪至 160 个，产出 Q4_K_M（14.08 GiB）与 Q3_K_M（11.64 GiB）两档核心权重，共享同一 PLE 分片（10.73 GiB）。定位专精中文文学写作与酒馆（SillyTavern）角色扮演，主动裁掉代码与非中文专家。README 提供按 16/24/32G 内存+8G 显存分档的选型表、Strata 与 llama.cpp 启动参数、SHA-256 校验值及对未剪枝基线的四维盲评数据；剪枝工艺与评测集不公开，采用 Apache-2.0 协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每层专家 256→160 剪枝，Q4_K_M/Q3_K_M 两档 GGUF，共享 PLE 分片一次下载
- 按 16G/24G/32G+8G 显存主机分档给出上下文容量、吞吐与启动参数
- 兼容 Strata、llama.cpp、LM Studio 与 koboldcpp，内嵌中文对话模板
- 支持 DFlash2 投机解码与原生 reasoning_effort 档位

## 适用场景

- 家用游戏主机上零专家落盘运行大上下文中文写作模型
- SillyTavern 酒馆角色扮演
- 中文长文创作与剧情推演

## 场景标签

`聊天机器人` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L7: 面向 **16G+8G / 24G+8G / 32G+8G 家用游戏主机** 打造的 **Qwen4-35B-A3B 中文文学写作与角色扮演（SillyTavern）去审查剪枝版**。本发布采取**权重与使用方案开源、剪枝工艺与评测
> L17: - **定位边界**：本中文轨专精**中文文学写作、酒馆角色扮演、日常逻辑推理与中文世界知识**；编程代码与非中文多语能力已主动让位（英文创作请使用独立的 英文轨仓库）。
> L14: - **面向消费级 8G 显存机的结构裁剪**：每层 256 个路由专家裁剪 37.5% 至 **160 个**（每次激活仍为 `top-8`），主动裁剪代码编程与非目标语种冗余专家，将全部非专家关键层（注意力、超连接、门控路由、

## 星数曲线

```mermaid
xychart-beta
    title "FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-21 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `507b58377fc6` · [字段定义](../../DATASET.md)*
