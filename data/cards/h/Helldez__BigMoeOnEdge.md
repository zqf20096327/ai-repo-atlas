# Helldez/BigMoeOnEdge

⭐ 1,499 · C++ · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Helldez/BigMoeOnEdge) · 个人维护

**在内存不足的设备上运行超大 MoE 模型的本地推理引擎**

基于 llama.cpp 公共 API 构建的 MoE 推理引擎：把常用专家与每 token 必需权重留在 VRAM/RAM，其余专家按需从闪存原位读取（只读不写），以三级缓存（VRAM/RAM/Flash）承载超过内存容量的 MoE GGUF 模型。带 --auto 规划器，通过读取模型头并实测机器（内存、存储速度、各计算单元）自动决定权重分布与缓存大小。提供桌面/手机应用与 bmoe-cli/bmoe-server，服务器暴露 OpenAI 与 Anthropic 兼容 API，可一键接入多种编码 Agent。发布覆盖 Android/iOS/macOS/Windows/Linux 的安装包与 AppImage，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级缓存（VRAM/RAM/Flash）流式读取超出内存的 MoE 专家权重
- --auto 规划器实测机器后自动生成部署方案并记忆更快配置
- bmoe-server 提供 OpenAI 与 Anthropic 兼容 API（含流式、工具调用、图像）
- 可连接 Claude Code、Codex CLI、Cline 等编码 Agent 并可回滚其配置

## 适用场景

- 在 12GB 内存手机或 16GB 笔记本上运行 35B 以上参数的 MoE 模型
- 为本地编码 Agent 提供兼容 OpenAI API 的推理后端
- 在无 GPU 的纯 CPU 环境从 SSD 流式运行大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L39: You run it as a desktop or phone app, or as `bmoe-server`, which speaks the OpenAI and Anthropic APIs
> L15: and Linux. It is built on llama.cpp.
> L66: |Experts beyond RAM|streamed from flash, cached in RAM and VRAM|OS page cache; read from disk behind its GPU expert

## 星数曲线

```mermaid
xychart-beta
    title "Helldez/BigMoeOnEdge 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 714 --> 1570
    line [785, 839, 850, 862, 970, 1010, 1030, 1040, 1056, 1071, 1085, 1100, 1128, 1170, 1200, 1217, 1253, 1276, 1296, 1326, 1364, 1402, 1429, 1454, 1499, 1499]
```

2026-11-12 785 → 2026-12-11 1,499（+714）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a390c2dc1c3b` · [字段定义](../../DATASET.md)*
