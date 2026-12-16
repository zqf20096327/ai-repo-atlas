# pie-project/pie

⭐ 250 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/pie-project/pie) · [官网](https://pie-project.org) · 组织维护

**面向 LLM 等模型服务的高性能可编程推理引擎**

Pie 通过运行在模型旁的 WebAssembly 程序（inferlet）来驱动推理：inferlet 拥有自己的状态，可将自定义 epilogue 编译为 GPU kernel，解码、采样、缓存与 agent 循环可用 Python/JavaScript/Rust 按应用编写。模型本身也以 Poem 语言编写，覆盖语言、视觉、图像与视频。整体打包为约 60 MB 单一二进制，不依赖 Python 或 PyTorch 运行时。提供 install 脚本安装、pie serve 服务及 OpenAI/Anthropic/Gemini 兼容 API，并可从源码用 cargo 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- inferlet 以 WebAssembly 形式运行在模型旁，可编译自定义 epilogue 为 GPU kernel
- 单一 ~60 MB 二进制，无需 Python/PyTorch 运行时
- 同一端口兼容 OpenAI、Anthropic、Gemini 三种 API
- WorkingSet 句柄支持状态跨轮持有与零设备内存 fork

## 适用场景

- 为 LLM 应用搭建自托管推理服务
- 按应用定制解码、采样与缓存策略
- 多轮对话中跨轮持有并 fork 会话状态
- 语言、视觉、图像与视频模型的统一服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Pie runs WebAssembly programs—*inferlets*—directly next to the
> L13: image, and video. Everything ships as one ~60 MB binary with no Python or
> L68: `pie serve` also speaks the

## 星数曲线

```mermaid
xychart-beta
    title "pie-project/pie 星数(近 9 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16"]
    y-axis "stars" 239 --> 251
    line [240, 242, 244, 245, 246, 247, 249, 250, 250]
```

2026-11-17 240 → 2026-12-16 250（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a9f3c8d3eb22` · [字段定义](../../DATASET.md)*
