# NVIDIA/garak

⭐ 12,997 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA/garak) · [官网](https://discord.gg/uVch4puUCs) · 组织维护

**面向 LLM 应用的漏洞扫描与红队测试 CLI 工具**

NVIDIA 维护的开源命令行工具，检测 LLM 应用是否会在非预期方式下失败。采用插件架构：generators 连接被测系统，probes 发送攻击性提示（190+ 个，覆盖越狱、提示注入、数据泄露、幻觉、毒性等），detectors 检查响应，buffs 变换提示，evaluators 评分。探针带 OWASP LLM Top 10、AVID、CWE 等分类标签，支持按标签运行与按分类汇总。结果以 JSONL 报告、日志与命中清单输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 190+ 探针覆盖越狱、提示注入、数据泄露、幻觉等弱点类别
- 五类插件架构（generator/probe/detector/buff/harness），可自定义插件
- 探针按 OWASP LLM Top 10、AVID、CWE 等分类法打标，支持 --taxonomy 汇总
- 支持本地模型（Hugging Face/Ollama/llama.cpp）与多种模型 API 作为扫描目标

## 适用场景

- 上线前扫描自建 LLM 应用是否易受提示注入与越狱攻击
- 按 OWASP LLM Top 10 标签对模型做合规性安全评估
- 对本地 Hugging Face 模型运行特定越狱探针测试

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L5: `garak` checks if an LLM-backed application can be made to fail in a way we don't want. It has more than 190 probes 
> L36: * generators connect `garak` to the system you're testing
> L44: currently supports:

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/garak 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9901 --> 13278
    line [10182, 10199, 10212, 10220, 10238, 10265, 10281, 10299, 10311, 10320, 10332, 10349, 10380, 10397, 10409, 10412, 10424, 10444, 10458, 10480, 10497, 10508, 10783, 11830, 12466, 12876, 12997]
```

2026-11-26 10,182 → 2026-12-25 12,997（+2,815）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `42c4bc7e5a66` · [字段定义](../../DATASET.md)*
