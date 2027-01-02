# 47thtechcorner/RayCodes_HorizonKV

⭐ 3 · HTML · 推送 2026-12-28 · [GitHub](https://github.com/47thtechcorner/RayCodes_HorizonKV) · [官网](https://youtu.be/nOMOyyguFKM) · 个人维护

**Windows 本地推理与 KV-cache 分页引擎的复现实验仓库**

面向 Windows 平台的可复现实验仓库，将本地 Nanbeige 4.3 3B 模型在 Ollama 中的推理测试与 HorizonKV 的 NVMe KV-cache 分页引擎基准分开运行。提供三条生产测试工作流（隐藏事实查找、编码 Agent 追踪、多工作区规划），通过 Python 3.11+ 虚拟环境和 main.py 管线执行。声明支持在本地 NVMe 上以 AES-256-GCM 加密缓存页、将冷注意力块卸载到 SSD 层以约束活动 GPU KV cache 内存。Roadmap 中注明 llama.cpp/GGUF 兼容探测依赖上游支持落地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Nanbeige 4.3 3B Ollama 推理与 HorizonKV NVMe KV-cache 基准分离运行
- 三条测试工作流：隐藏事实查找、仓库 bug 路径追踪、跨三目录修复规划
- NVMe 缓存页 AES-256-GCM 加密，冷注意力块卸载到 SSD 层
- 毫秒级恢复长上下文会话，无需重读文档

## 适用场景

- 在有限 GPU 显存下运行超长上下文推理实验
- 本地加密保存敏感长上下文缓存页
- 测量本地 LLM 生成指标并与缓存引擎微基准分开对比

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: > A reproducible Windows-first laboratory comparing local **Nanbeige 4.3 3B** inference in Ollama separately from *
> L15: ## 📊 Production Test Workflows
> L46: ## Future Feature Roadmap

## 星数曲线

```mermaid
xychart-beta
    title "47thtechcorner/RayCodes_HorizonKV 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `b098d3b3db08` · [字段定义](../../DATASET.md)*
