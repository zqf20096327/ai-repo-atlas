# lambdasec/frame

⭐ 148 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/lambdasec/frame) · [官网](https://lambdasec.github.io/) · 组织维护

**面向应用安全团队的统一 SAST 扫描工具：代码、依赖、密钥、IaC 与 AI 调用一体扫描**

以 Python 包分发的静态应用安全测试（SAST）工具，通过污点数据流跟踪定位漏洞，并用基于 Z3 的分离逻辑引擎证明可达性，输出 SARIF/JSON/Markdown/GitLab SAST 等报告。扫描范围覆盖五种语言的代码、11 个生态的依赖、git 历史中的密钥、Kubernetes/Dockerfile/Terraform/CloudFormation 的 IaC、容器镜像内 OS 包，以及提示注入与 MCP 服务器等 AI 应用安全问题。可选 LLM 层补充业务逻辑与授权缺陷的检测与修复建议，支持任意 OpenAI 兼容端点包括本地模型，可完全离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Z3 分离逻辑引擎的求解器证明，证据分级 ladder（matched→runtime-confirmed）
- 五语言跨文件污点分析、100+ 漏洞类型、121 个框架包
- 依赖按可达性排序并自动升级验证，附 SBOM/VEX 与许可证策略
- 可选 LLM 层（--ai/--hunt）与 OpenAI 兼容模型配合，MCP 服务器供编码代理调用

## 适用场景

- 在 CI 中扫描代码注入、SSRF、IDOR 等漏洞并只对已证明的发现拦截
- 审计依赖、密钥与 git 历史中的凭证泄露
- 检查 Kubernetes/Terraform 等基础设施代码的合规策略
- 检测 LLM 应用中的提示注入与 MCP 工具元数据隐患

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: Frame finds vulnerabilities by **following attacker data through your code**, across functions, files and layers, a
> L49: - **AI applications**: prompt injection, model output reaching a sink, and MCP servers, including hidden instructio
> L58: - **Runs on open models, local or hosted**: an optional LLM layer adds recall for business-logic and authorization 

## 星数曲线

```mermaid
xychart-beta
    title "lambdasec/frame 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 124 --> 150
    line [126, 129, 132, 134, 140, 141, 142, 143, 144, 145, 147, 148, 148]
```

2026-11-25 126 → 2026-12-24 148（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `263b5bf26163` · [字段定义](../../DATASET.md)*
