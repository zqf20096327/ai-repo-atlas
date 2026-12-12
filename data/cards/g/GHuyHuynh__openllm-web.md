# GHuyHuynh/openllm-web

⭐ 10 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/GHuyHuynh/openllm-web) · [官网](https://openllm-web.vercel.app/) · 个人维护

**自托管浏览器内 LLM 聊天应用：模型在用户 GPU 上推理**

基于 React 19 + TypeScript + Vite 的自托管聊天应用，模型 Llama-3.2-1B-Instruct（4-bit）通过 WebLLM 在用户浏览器 WebGPU 上运行，无推理服务器；对话数据用 Dexie/IndexedDB 全部存于本地浏览器，支持流式响应、消息编辑与重生成、可中断流。权重约 1 GB 首次聊天时下载并由浏览器缓存；无 WebGPU 的浏览器会收到错误提示。部署为 Vercel 静态站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型在浏览器内 WebGPU 推理，无后端推理服务器（Web Worker 运行 WebLLM）
- IndexedDB 本地优先存储，支持离线能力
- 流式响应支持中止，消息可编辑与重生成
- 按 GPU 是否支持 shader-f16 自动选择 q4f16_1/q4f32_1 量化构建

## 适用场景

- 无需自建推理服务即可自托管一个聊天网页
- 对话记录保留在本地浏览器的场景
- 在支持 WebGPU 的设备上离线使用模型对话

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: An open-source, self-hosted, open access LLM chat application, featuring local-first (browser storage) data storage 
> L23: - **AI Integration**: In-browser inference with WebLLM (WebGPU) and the Vercel AI SDK transport interface
> L37: The model (`Llama-3.2-1B-Instruct`, 4-bit quantized) runs in the user's browser with WebLLM on WebGPU. There is no 

## 星数曲线

```mermaid
xychart-beta
    title "GHuyHuynh/openllm-web 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b57f001f9f23` · [字段定义](../../DATASET.md)*
