# AlexandruGirlea/precommiteu

⭐ 13 · Python · Apache-2.0 · 推送 2026-11-04 · [GitHub](https://github.com/AlexandruGirlea/precommiteu) · [官网](https://precommit.eu) · 个人维护

**本地离线扫描代码是否违反八部欧盟法规的 AI 工具**

precommitEU 使用生成式 AI 审查源码、跨文件追踪引用，输出附引文证据的欧盟法规（GDPR、EU AI Act、NIS2、DORA 等 8 部）潜在违规报告。扫描器以 Python wheel 发布，模型权重经 Hugging Face 单独下载；下载后可在包括气隙环境在内的本地运行，无外部 LLM API 与密钥。检测器提出候选，验证器须在文件中逐字定位引文才确认为发现，未通过者标记为 advisory。要求 32 GB 内存与约 23 GB 模型文件；提供本地 Web UI、CLI 与 GitHub Actions CI 部署（自托管 runner）。README 声明合规扫描不构成合规签字。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 部欧盟法规对应 6 个适配器包，按 --regulations 选择运行
- 验证器逐字定位引文方可确认为发现，未过验证的候选降级为 advisory
- 安装后完全离线运行，支持气隙环境；代码不出本机
- 增量扫描：已完成文件记录缓存，仅分析变更文件

## 适用场景

- 在气隙环境中对私有代码做欧盟法规合规扫描
- 在 CI 中扫描 PR 变更文件并以退出码门禁合并
- 通过本地 Web UI 观察扫描进度与发现结果

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L29: precommitEU uses generative AI to review source code, follow relevant code
> L33: the scanner, llama.cpp runtime and model bundle once; every model then runs
> L176: - **Your code never leaves your machine.** All analysis runs on local

## 星数曲线

```mermaid
xychart-beta
    title "AlexandruGirlea/precommiteu 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `50c57d3ca956` · [字段定义](../../DATASET.md)*
