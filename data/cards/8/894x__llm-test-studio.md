# 894x/llm-test-studio

⭐ 13 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/894x/llm-test-studio) · [官网](https://eval.new2api.cn) · 个人维护 · 中文 README

**面向开发者的 LLM API 测试与基准工具：验证网关与渠道**

提供桌面应用与 Go CLI 两种形态的 LLM API 测试工具：验证 OpenAI 兼容接口的请求参数、SSE 流式、工具调用、结构化输出与错误处理；支持固定并发与开环负载测试，测量 TTFT、TPOT、吞吐与 SLA；可将同一逻辑模型映射到多个渠道并对 2-16 份报告做基线对比；内置 Seedance、Wan、MiniMax 视频 API 测试套件；数据评测依赖 Inspect AI 与 uv 准备的 Python 环境。报告支持 JSON/HTML/PNG/PDF 导出，运行历史存于本地 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 兼容性验证：SSE、工具调用、多模态、token 用量
- 负载测试测量 TTFT/TPOT/吞吐并支持 SLA 阈值判定
- 多渠道同模型的功能与性能报告对比（2-16 份对基线）
- 桌面与 CLI 共享 Go 运行时，Case/Suite/Plan 文件化管理

## 适用场景

- 测试自定义 Base URL 的 OpenAI 兼容网关连通性与功能
- 对比多个渠道服务同一逻辑模型的表现差异
- 用 CLI 做 API 自动化回归检查
- 跑 GSM8K/MMLU-Pro 等数据集评测并查看逐样本分数

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Open-source LLM API testing and benchmarking.
> L27: - **LLM load testing.** Run single requests, fixed concurrency, or open-loop requests per second. Measure end-to-en
> L28: - **AI gateway and provider comparison.** Run the same test plan for one logical model across channels, then compar

## 星数曲线

```mermaid
xychart-beta
    title "894x/llm-test-studio 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 13, 13]
```

2026-12-09 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6ea1228934b6` · [字段定义](../../DATASET.md)*
