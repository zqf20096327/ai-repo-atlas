# landpai/cwick

⭐ 277 · C · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/landpai/cwick) · [官网](https://www.landpai.cn/?lang=en) · 个人维护

**Apple Silicon Mac 上的纯 C 端侧大模型推理引擎**

单一 C 二进制、无第三方依赖的端侧推理引擎，在 Apple Silicon 上按原样读取完整 checkpoint（不剪枝、不降低 top-k、无转换步骤），通过 OpenAI 兼容 API 提供 text/多模态、图像、视频、音乐与语音等十余个模型的服务；权重主体驻留 SSD，按专家逐 token 跨总线读取。项目本身由 AI agent 在优化—编译—基准—反馈循环中从零编写。限制：仅支持 Apple Silicon 与特定 checkpoint 清单，不支持 NVIDIA/ROCm。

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

- 纯 C11 单二进制，无 Python、无第三方依赖，checkpoint 按发布原样读取
- 支持 15 个完整 checkpoint，覆盖文本、图像、视频、音乐与语音管线
- OpenAI 兼容 API + /v1/models/switch 热切换，同一时间常驻一个模型
- SSD 作为内存层级的 MoE 专家流式读取，Metal 为默认后端

## 适用场景

- 在一台 Apple Silicon Mac 上本地运行完整的大模型
- 通过 OpenAI 兼容 API 接入本地 text/图像/视频/音乐/语音生成
- 为已有的 coding agent 或桌面聊天应用提供本地模型后端

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: **CWICK runs a complete, never-pruned large model on a single Apple Silicon Mac.**
> L9: checkpoint as published and serves it through an OpenAI-compatible API.
> L147: * **NVIDIA and ROCm are not supported.** This is a deliberately narrow engine for

## 星数曲线

```mermaid
xychart-beta
    title "landpai/cwick 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 260 --> 278
    line [261, 267, 268, 271, 275, 276, 277, 277]
```

2026-12-14 261 → 2027-01-02 277（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `294fe03384e9` · [字段定义](../../DATASET.md)*
