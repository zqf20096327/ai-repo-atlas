# shen-shanshan/vllm-dev-skills

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/shen-shanshan/vllm-dev-skills) · [官网](https://shen-shanshan.github.io/vllm-dev-skills/) · 个人维护 · 中文 README

**为 vLLM 开发者提供覆盖开发全生命周期的 Claude Code 技能集**

一组面向 Claude Code 的 agent 技能，覆盖 vLLM 开发生命周期各环节：ROCm 开发环境准备（容器内一键初始化、可跳过已完成步骤）、贡献机会发现、中文教程生成、功能设计与 RFC 起草、ROCm 代码贡献与 PR 描述生成、测试与基准脚本生成、PR 分析与审查报告，以及知乎/公众号格式的中文技术博客写作。技能组合成完整开发闭环，用自然语言描述任务即可由 agent 匹配技能。部分技能编码作者个人环境与风格，README 建议用户 fork 定制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个技能覆盖发现/学习/设计/开发/测试/提交/分享的开发闭环
- vllm-rocm-env-prepare 在 nightly 容器内一键搭建开发环境并跳过已完成步骤
- 生成中文技术教程与博客，含知乎与公众号适配版本
- infx-config-alignment 在基准运行前比对本地与 CI 配置差异并等待确认

## 适用场景

- 为 vLLM 社区寻找可贡献的任务与待解决问题
- 为 vLLM 功能或模型生成中文学习教程
- 在 AMD ROCm 环境实现仅限 ROCm 路径的代码变更并维护 PR 描述
- 将性能优化工作整理成中文技术博客发布

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: A curated collection of Claude Code agent skills that accelerate the entire vLLM development lifecycle — from unders
> L39: These skills are not meant to be called one by one. Together they cover one development loop, from finding a proble

## 星数曲线

```mermaid
xychart-beta
    title "shen-shanshan/vllm-dev-skills 星数(近 5 点)"
    x-axis ["2026-11-16", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-07"]
    y-axis "stars" 32 --> 38
    line [33, 35, 36, 37, 37]
```

2026-11-16 33 → 2026-12-07 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `d3af01641a18` · [字段定义](../../DATASET.md)*
