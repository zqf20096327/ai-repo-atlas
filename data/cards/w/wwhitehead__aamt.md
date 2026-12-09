# wwhitehead/aamt

⭐ 4 · TypeScript · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/wwhitehead/aamt) · [官网](https://asamanthinks.com/aamt) · 个人维护

**本地 AI 的 GPU 原生文件格式与运行时：权重、记忆、世界合一**

.aamt 是面向本地 AI 的文件格式规范，将量化权重、agent 记忆索引（4 维空间树）、世界状态与代码以内容寻址分层的单一内存映射文件存储，附带 CLI 运行时通过 WebGPU compute shader 读取权重做本地推理，并支持 OpenAI API 兼容的本地服务与 MCP server。提供 npm 包、C++17 核心与 C ABI（Python/WebAssembly/C# 绑定）、Hugging Face transformers 加载器和烘焙工具。规范对个人、研究与小团队免费，商业使用需另行许可；完整推理引擎不在仓库内，随 npm 包分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件封装 5 层：model、world、mind、experience、code，逐记录 SHA-384 校验
- 权重按 WebGPU compute shader 内循环布局打包（int4/ternary/1-bit）
- hexadeca-tree 4 维记忆索引，100 万记录路由中位数约 230–370 ns
- Ed25519 签名目录校验模型，可 replay 的 40 字节决策日志

## 适用场景

- 本地 GPU 上运行量化模型并保留 agent 记忆与状态
- 把 safetensors 权重烘焙成 GPU 友好的单一文件
- 在浏览器或 Node 中校验和复现文件内计算结果

## 场景标签

`Agent 记忆` `推理引擎` `模型量化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The GPU-native file format for local AI.**
> L23: `aamt` is the runtime: the engine that runs complete models from `.aamt` files,
> L91: |Built around|PyTorch|ggml / llama.cpp|**WebGPU compute**: Dawn in Node, or a browser; Dawn targets Metal, Vulkan a

## 星数曲线

```mermaid
xychart-beta
    title "wwhitehead/aamt 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-09 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `f9952aff06f7` · [字段定义](../../DATASET.md)*
