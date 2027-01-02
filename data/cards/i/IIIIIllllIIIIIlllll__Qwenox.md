# IIIIIllllIIIIIlllll/Qwenox

⭐ 179 · C++ · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/IIIIIllllIIIIIlllll/Qwenox) · 个人维护 · 中文 README

**面向 AMD AI MAX 395 的本地推理框架，部署 qwen3.8-flash-next**

为 AMD AI MAX 395（Strix Halo / gfx1151 架构）定制的推理框架，支持 Linux 和 Windows，仅支持部署 qwen3.8-flash-next 模型。README 可见部分为致谢章节，说明项目借鉴了 llama.cpp 的 GGUF 格式与量化方案、AMD ROCm/HIP 生态的开源工作以及社区算子库实现。项目声明为独立开发，与所列项目无官方隶属关系，且明确标注仅供参考学习使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 AMD AI MAX 395（gfx1151）定制
- Linux 与 Windows 双平台运行
- 支持部署 qwen3.8-flash-next
- 涉及 HIP 4-bit WMMA 加速路径等底层实现

## 适用场景

- 在 AI MAX 395 平台上本地运行 qwen3.8-flash-next
- 学习 AMD GPU 上的 LLM 推理实现
- 参考 Strix Halo 平台的推理工程实践

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: - **llama.cpp** — 感谢其在 GGUF 格式规范、量化方案、Jinja 模板引擎、采样逻辑及评测方法上的开创性工作与开源贡献。
> L9: - **radiance / libhalo** — 感谢开源社区针对 AMD `gfx1151` 架构构建的底层算子库，为本项目的硬件算子探索提供了宝贵参考。

## 星数曲线

```mermaid
xychart-beta
    title "IIIIIllllIIIIIlllll/Qwenox 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 152 --> 181
    line [155, 154, 156, 159, 161, 162, 164, 165, 168, 169, 171, 172, 173, 174, 175, 176, 178, 179, 179]
```

2026-11-28 155 → 2027-01-02 179（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `a858fa91c49e` · [字段定义](../../DATASET.md)*
