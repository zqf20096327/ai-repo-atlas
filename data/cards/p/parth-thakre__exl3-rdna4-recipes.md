# parth-thakre/exl3-rdna4-recipes

⭐ 34 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/parth-thakre/exl3-rdna4-recipes) · 个人维护

**在 AMD RDNA4 GPU 本地运行 LLM 的发行版与配方集**

RDNA4 Lab 是面向 16 GB AMD Radeon RX 9070 XT 的本地 LLM 运行方案：打包 TabbyAPI 与 ExLlamaV3（含 RDNA4 + Zen 5 补丁栈），提供 Desktop headroom 与 Full GPU 两种显存模式，附带模型推荐、硬件检查、Open WebUI 与编码工具连接。分发形式含 Linux AppImage、Fedora RPM、DEB、Docker/Podman 容器与 Windows WSL2 预设；用户直接获得本地推理输出。基准表给出各模型 tok/s、KLD 与上下文/槽位上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打包 TabbyAPI + ExLlamaV3（45-commit RDNA4 + Zen 5 栈）
- Desktop headroom 与 Full GPU 两种显存划分模式
- 提供 AppImage/RPM/DEB、Docker/Podman、WSL2 多种分发形式
- 附各模型在 RX 9070 XT 上的 tok/s 与 KLD 基准表

## 适用场景

- 在 RX 9070 XT 上本地跑 Muse-Glimmer、Qwen 等模型
- 16 GB 显存下按 Desktop/Full GPU 模式管理上下文与槽位
- 配合 Open WebUI 与编码工具搭建本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Run language models locally on a 16 GB AMD Radeon RX 9070 XT.**
> L54: RDNA4 Lab pairs TabbyAPI (`e0a192d8`) with ExLlamaV3 (`2ebd5193`, 45-commit RDNA4 + Zen 5 stack). On a dedicated RX

## 星数曲线

```mermaid
xychart-beta
    title "parth-thakre/exl3-rdna4-recipes 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 14 --> 35
    line [15, 17, 18, 19, 20, 21, 22, 23, 24, 26, 30, 33, 34]
```

2026-12-04 15 → 2026-12-27 34（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `178edde9ec91` · [字段定义](../../DATASET.md)*
