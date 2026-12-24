# 47thtechcorner/RayCodes_Qwen4Strata

⭐ 9 · HTML · 推送 2026-12-06 · [GitHub](https://github.com/47thtechcorner/RayCodes_Qwen4Strata) · [官网](https://youtu.be/LkgbR30aXco) · 个人维护

**在 4GB 显存 Windows 本地运行 Qwen MoE 的推理管线**

提供在消费级 Windows 硬件上本地运行阿里 Qwen4-35B-A3B（57B 参数 MoE）的教程与流水线：GPU 常驻约 3B 活跃专家，20.5B 词表从 NVMe SSD 以 PLE 流式读取，配合 MTP drafting 降低延迟。通过 venv + pip 安装依赖，运行本地服务器后执行 main.py 流水线；本地暴露 OpenAI/Anthropic 兼容 API，输出 HTML 审计报告等交付物。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 低显存 MoE 加速：活跃专家驻留 GPU，词表从 NVMe 流式加载
- 本地暴露 OpenAI 与 Anthropic 兼容 API，供脚本与 coding agent 调用
- 提供三条测试工作流：消息发送器缺陷定位、备份脚本风险检查、账表错误审计
- 路线图含按显存/NVMe 吞吐自动调参与实时 token/s 遥测

## 适用场景

- 不把内部 Python 源码发送到云端 API 的本地安全审计
- 批量核对财务导出表中的重复发票与税额问题
- 低显存消费级显卡上本地运行大参数 MoE 模型

## 场景标签

`教程课程` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L13: > **Run Alibaba's 57B-parameter Qwen4-35B-A3B Mixture-of-Experts model locally on consumer Windows hardware by keep
> L46: - 💳 **Zero-Cost Local Agent Endpoint:** Expose OpenAI- and Anthropic-compatible APIs locally so Python scripts and 

## 星数曲线

```mermaid
xychart-beta
    title "47thtechcorner/RayCodes_Qwen4Strata 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-24"]
    y-axis "stars" 3 --> 10
    line [4, 7, 8, 9, 8, 9, 9]
```

2026-12-07 4 → 2026-12-24 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4e24155ae235` · [字段定义](../../DATASET.md)*
