# DataDog/datadog-saist

⭐ 111 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/DataDog/datadog-saist) · [官网](https://docs.datadoghq.com/security/code_security/) · 组织维护

**AI-native SAST 工具：用 LLM 扫描代码漏洞**

Datadog 开源的静态安全测试（SAST）工具，通过 LLM 而非纯规则解析来发现代码漏洞。工作方式：以 Tree-sitter 解析构建项目上下文，用检测与验证两类模型分别识别漏洞并校验结果，输出标准 SARIF 报告。支持 13 种编程语言，可单机独立运行，也可接入 Datadog Code Security；检测规则从 Datadog 托管的公开 API 拉取，无需 Datadog 账号。项目处于 preview 阶段，需自备 Anthropic/OpenAI/Gemini 的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 用 LLM 做漏洞检测与结果验证的双模型流程
- 支持 Go/Java/Python/C++ 等 13 种语言
- 生成行业标准 SARIF 报告
- 跨文件上下文索引（可用 --skip-indexing 关闭以省内存）

## 适用场景

- 在本地对项目目录做 AI 静态安全扫描
- 将扫描结果以 SARIF 接入现有安全流程
- 在 CI 之外独立评估 LLM 检测代码漏洞的效果

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  This project is an AI-Native SAST tool. Unlike traditional SAST tools that rely solely on
> L5:  OpenAI, or Gemini from Google) to find vulnerabilities.
> L18:  - **SARIF Output**: Generates industry-standard SARIF reports

## 星数曲线

```mermaid
xychart-beta
    title "DataDog/datadog-saist 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-15", "2026-11-25", "2026-12-05", "2026-12-08"]
    y-axis "stars" 107 --> 112
    line [109, 108, 109, 110, 111, 111]
```

2026-11-08 109 → 2026-12-08 111（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5298219aa25c` · [字段定义](../../DATASET.md)*
