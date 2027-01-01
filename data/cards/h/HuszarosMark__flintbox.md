# HuszarosMark/flintbox

⭐ 4 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/HuszarosMark/flintbox) · [官网](https://github.com/HuszarosMark/flintbox/releases/latest) · 个人维护

**Windows 本地运行/微调/构建开源大模型的桌面套件**

面向 Windows 的本地大模型套件，含五个共享数据与模型列表的程序：本地 Agent（工具调用、MCP、子代理、权限）、带引用的混合检索 RAG、训练数据准备、Model Builder（QLoRA/LoRA/DoRA/DPO/ORPO/持续预训练/小型模型构建）以及面向局域网的带密钥模型服务器。推理默认捆绑 llama.cpp Vulkan 构建，兼容 OpenAI 格式端点，模型导出为 GGUF；训练要求 NVIDIA GPU 6 GB VRAM 起步，非 NVIDIA 机器回退 CPU 版 PyTorch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个程序共享一个数据文件夹、模型列表与训练环境
- Agent 提供 23 个内置工具、MCP（stdio/HTTP/SSE）与并行子代理
- 训练输出独立 GGUF 与 adapter GGUF，可脱离本套件运行
- 混合检索：BM25+嵌入+倒数排序融合+交叉编码器重排

## 适用场景

- 在自己的 Windows 电脑上对开源模型做 QLoRA/DPO 微调
- 用本地文档和网站搭建带引用的私有知识库问答
- 给局域网其他电脑提供带访问密钥的模型服务器
- 通过层继承与蒸馏构建自己的小型模型

## 场景标签

`文档问答` `RAG` `微调` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L36: |**Flintbox**|*Use.* An agent for local models that works on your files: tool calling, MCP connectors, skills, suba
> L39: |**Flintbox Model Builder**|*Adapt and build.* QLoRA, LoRA, DoRA, full fine-tuning, continued pretraining, DPO, ORP
> L40: |**Flintbox Serve**|*Serve.* A model server for the other computers on the network: access keys with limits, a fair

## 星数曲线

```mermaid
xychart-beta
    title "HuszarosMark/flintbox 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `91a9bc29d947` · [字段定义](../../DATASET.md)*
