# fournarin/llm-knobs

⭐ 4 · HTML · MIT · 推送 2027-01-01 · [GitHub](https://github.com/fournarin/llm-knobs) · [官网](https://fournarin.github.io/llm-knobs/) · 个人维护 · 中文 README

**浏览器里交互式学 LLM 推理原理的教学站**

一个纯静态的交互式课程站点，用 3D 可视化和可调参数的实验台讲解 LLM 运行机制，覆盖 18 课：采样参数、KV cache、投机解码、量化、MoE、RoPE、RAG 检索、Agent、评测等。页面数值由 math.js 实时计算，结论以测试用例校验，模型结构来自 Hugging Face config.json。无需安装和构建，浏览器直接打开 index.html，支持手机与离线使用，提供 EN/ไทย/中文三语切换，并附每课引用的原始论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 课交互式实验台，数值由 assets/math.js 实时计算并可分享链接
- KV cache 计算器覆盖 Llama/Qwen/Mistral/Phi/Mixtral 任意上下文与并发
- 文中的量化结论以 tests/math.test.js 测试校验（含 20 万次投机采样分布校验）
- 纯 HTML/CSS/JS，无构建、无网络请求、离线可用，three.js 本地内置

## 适用场景

- 面试前系统过一遍 LLM 推理各主题的常见问题
- 教学或自学时拖动参数观察温度/top-p 对候选 token 的影响
- 快速估算某个模型在指定 GPU 和上下文长度下能否装下

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Interactive lessons on how LLMs actually run. Turn a knob, watch the real numbers move.
> L13: Each lesson is one page: a short explanation, a bench you can play with, and the interview questions the topic tend
> L54: Plain HTML, CSS and JavaScript. No install, no build step, no network requests, no tracking. It works offline. The 

## 星数曲线

```mermaid
xychart-beta
    title "fournarin/llm-knobs 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3f48bdd7af6c` · [字段定义](../../DATASET.md)*
