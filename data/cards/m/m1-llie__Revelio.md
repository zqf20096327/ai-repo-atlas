# m1-llie/Revelio

⭐ 33 · Python · 推送 2026-10-26 · [GitHub](https://github.com/m1-llie/Revelio) · [官网](https://arxiv.org/pdf/2606.22263) · 个人维护

**仓库级 C/C++ 内存安全漏洞检测 Agent，以 sanitizer 复现确认发现**

面向大规模 C/C++ 代码库的两阶段检测 agent：第一阶段用廉价模型高召回地生成漏洞假设（tree-sitter 静态预处理、多角度 LLM 提议、triage 去重与排序），第二阶段由更强模型迭代构造 PoV 输入，在 Docker 容器内经 AddressSanitizer/UBSan/MSan 运行确认，仅报告可复现的崩溃并输出报告、PoV 输入与生成脚本。需 Python ≥3.10 与 Docker/Podman，通过 LiteLLM 接入各家模型，支持 OSS-Fuzz/ARVO 镜像与本地项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段架构：廉价模型生成假设，强模型+sanitizer 确认
- 每项发现附可执行 PoV，编排器独立重放防伪造
- 模型分档可配（--hypothesis-model / --pov-model），含成本与步数上限
- 兼容 ARVO/OSS-Fuzz Docker 镜像，支持从 hypotheses.json 断点续跑

## 适用场景

- 扫描大型 C/C++ 开源项目的内存安全漏洞并获取可复现用例
- 对 OSS-Fuzz 长期 fuzz 过的成熟项目做零日漏洞挖掘
- 在给定预算与时间约束下批量审计代码库

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L7: Revelio is an end-to-end AI agent that discovers memory-safety vulnerabilities in large C/C++ codebases, and only re
> L10: - **Confirms** each candidate by building a PoV input and running the program under AddressSanitizer / UBSan / MSan

## 星数曲线

```mermaid
xychart-beta
    title "m1-llie/Revelio 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-20", "2026-11-28", "2026-12-08"]
    y-axis "stars" 30 --> 34
    line [33, 31, 32, 33, 33]
```

2026-11-08 33 → 2026-12-08 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `23204684b1b4` · [字段定义](../../DATASET.md)*
