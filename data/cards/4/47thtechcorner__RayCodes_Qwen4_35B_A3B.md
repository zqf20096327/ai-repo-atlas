# 47thtechcorner/RayCodes_Qwen4_35B_A3B

⭐ 6 · HTML · 推送 2026-12-05 · [GitHub](https://github.com/47thtechcorner/RayCodes_Qwen4_35B_A3B) · [官网](https://youtu.be/GvgpbdvsDDc) · 个人维护

**在 16GB RAM/4GB 显存笔记本上本地运行 Qwen4-35B-A3B 的压力测试套件**

一个通过 Python 控制 llama-server 在本地运行 Qwen4-35B-A3B（35B MoE）的测试套件，采用低显存 offload 参数（-ngl 4、-c 1024、mmap）在 16GB RAM 笔记本上运行。内置四个生产型测试工作流：货运发票审计、云拓扑故障模拟器、临床剂量校验、崩溃日志复盘，各含输入样例与预期交付物。安装依赖 winget 安装 llama.cpp、Python 虚拟环境与 pip，权重从 Hugging Face 下载，面向想在低配硬件上本地运行大 MoE 模型的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python 控制的 llama-server 本地运行管线，低显存 offload 配置
- 四个带输入样例与预期输出的测试工作流
- 提供 OpenAI 兼容与 Anthropic 兼容端点，Apache 2.0 许可
- 附多模态支持与遥测面板等路线图

## 适用场景

- 在 16GB RAM 笔记本上测试运行大型 MoE 模型
- 用本地模型离线审计发票与合同条目
- 验证模型对缺失临床数据的零幻觉处理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: # Qwen4-35B-A3B Local `llama-server` Stress Suite
> L13: > Run Alibaba's 56.4B-weight **Qwen4-35B-A3B** (35B MoE + 20B Engram + 2B MTP) locally via Python-controlled `llama
> L39: python main.py

## 星数曲线

```mermaid
xychart-beta
    title "47thtechcorner/RayCodes_Qwen4_35B_A3B 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-14", "2026-12-23"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-07 3 → 2026-12-23 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `f9e8beed4e97` · [字段定义](../../DATASET.md)*
