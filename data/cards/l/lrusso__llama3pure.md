# lrusso/llama3pure

⭐ 26 · HTML · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lrusso/llama3pure) · [官网](https://lrusso.github.io/llama3pure) · 个人维护

**为 Llama 3/Gemma 提供 C 与 JavaScript 三种纯实现的推理引擎**

提供三套 Llama 3 推理引擎实现：桌面端纯 C、Node.js 纯 JavaScript、浏览器 Web 纯 JavaScript（WebGL 2/1 GPU 运行，无 WebGL 时回退纯 JS）。仅支持 Q8_0 格式 GGUF 模型，兼容 Llama 与 Gemma 两种架构。桌面端经 make 或 MSVC 编译，Node/Web 通过消息协议加载模型、以回调或 Worker 事件流式返回 token，支持系统提示词、温度/top-p/top-k 采样与多轮对话，超上下文时报错不生成。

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

- C / Node.js / Web 三套引擎，支持 Llama 与 Gemma 架构
- Web 引擎经 WebGL 2 在 GPU 上完整运行模型，token 流式输出
- Worker 分片读取 GGUF 文件，可加载超过 2 GB 的模型文件
- 附带可在本地文件直接运行的 standalone Web 版本

## 适用场景

- 在浏览器中不依赖服务端运行 Llama/Gemma 模型
- 在 Node.js 后端以纯 JS 方式做本地推理
- 桌面端编译单个 C 可执行文件运行 Q8_0 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Three inference engines for Llama 3: pure C for desktop systems, pure JavaScript for Node.js, and pure JavaScript fo
> L169: The Web column was tested in Chrome with WebGL 2. The larger models need about as much free graphics memory as the

## 星数曲线

```mermaid
xychart-beta
    title "lrusso/llama3pure 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-29 26 → 2026-12-28 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `88449758b2f7` · [字段定义](../../DATASET.md)*
