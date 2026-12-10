# notwitcheer/sm120-field-guide

⭐ 26 · CC-BY-4.0 · 推送 2026-09-09 · [GitHub](https://github.com/notwitcheer/sm120-field-guide) · 个人维护

**RTX 50 系（sm_120）本地跑 AI 的踩坑指南**

基于一台 RTX 5090 的实测笔记集：99 条条目覆盖 torch 版本钉子、推理服务（vLLM/sglang/llama.cpp）、单卡训练 draft heads、量化与显存适配、源码构建、评测方法论及图像/音频/语音负载。每条记录报错、机制、修复方案及验证日期与版本，并公开原始基准数据。面向拥有消费级 Blackwell 卡（sm_120）自建本地 AI 栈的用户；内容随栈演进可能过时，以 Verified 标记为准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 99 条条目按 7 个主题文件组织，每条含报错、机制、修复与验证日期
- 提供 5 分钟 torch 钉子快速检测（低于 2.7 无 sm_120 内核）
- 基准代码与原始数据公开（GitHub + HuggingFace 数据集）
- 覆盖推理服务、训练、量化、源码构建与评测方法七类问题

## 适用场景

- 在 RTX 50 系显卡上搭建本地 LLM 推理或训练栈前查阅已知坑
- 遇到 CUDA kernel 缺失、OOM、量化加载失败等问题时对照排查
- 设计本地模型评测流程时参考测量方法条目

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: **AI on consumer Blackwell. the fixes and footguns from one RTX 5090, measured honestly.**
> L5: every entry here is something I hit running modern AI on an RTX 50-series card: the error message, the mechanism beh
> L40: 99 entries across seven files, newest first in each.

## 星数曲线

```mermaid
xychart-beta
    title "notwitcheer/sm120-field-guide 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-03 26 → 2026-12-10 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `641bd4385b48` · [字段定义](../../DATASET.md)*
