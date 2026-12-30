# lrusso/llama3pure

⭐ 26 · HTML · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lrusso/llama3pure) · [官网](https://lrusso.github.io/llama3pure) · 个人维护

**三套 Llama 3/Gemma 纯 C 与纯 JS 推理引擎**

提供三个互相独立的推理引擎：面向桌面系统的 C 引擎（make 或 cl 编译，CLI 参数含采样与上下文配置）、面向 Node.js 的 JavaScript 引擎（load/generate 两步 API，回调流式输出 token）、面向浏览器 Web 环境的引擎（Web Worker 运行，WebGL 2/1 下模型整体跑在 GPU）。仅支持 Q8_0 格式 GGUF 文件，兼容 Llama 与 Gemma 架构，README 给出 5 个已测试模型清单及多轮对话、system prompt、上下文超限提示等行为说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C / Node.js / Web 三套引擎，Web 端经 WebGL 2 全模型跑 GPU
- 支持 Llama 与 Gemma 架构，仅限 Q8_0 GGUF 文件
- Web 引擎分片读取 GGUF 文件，可边下载边加载，支持超 2GB 文件
- 多轮对话、system prompt、流式 token 回调与上下文超限提示

## 适用场景

- 在桌面系统上从命令行本地运行 Llama 3 / Gemma GGUF 模型
- 在 Node.js 后端接入纯 JavaScript 推理引擎
- 在浏览器中不依赖服务器端推理直接加载并运行模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Three inference engines for Llama 3: pure C for desktop systems, pure JavaScript for Node.js, and pure JavaScript fo
> L100: Create the Worker as a module and send it the GGUF file (Q8_0) with type: "load". The Worker reads the file in pie
> L164: |MODEL|C|NODE.JS|WEB|

## 星数曲线

```mermaid
xychart-beta
    title "lrusso/llama3pure 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-01 26 → 2026-12-30 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `89a2e81bed54` · [字段定义](../../DATASET.md)*
