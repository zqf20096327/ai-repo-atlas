# lambdasec/frame

⭐ 147 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/lambdasec/frame) · [官网](https://lambdasec.github.io/) · 组织维护

**面向现代应用的统一开源 SAST 安全扫描工具**

以 Python 包发布的静态/动态安全分析工具，通过跟踪攻击者数据在代码中的流向并使用 Z3 求解器证明可达性来报告漏洞。扫描范围覆盖代码（5 种语言、121 个框架包）、依赖（OSV 离线匹配）、密钥（含 git 历史）、基础设施（Kubernetes/Terraform/CloudFormation）、容器、AI 应用（prompt injection、MCP）与运行中的应用。可选 LLM 层支持任意 OpenAI 兼容端点用于业务逻辑类缺陷的检测、分诊与修复建议，输出 SARIF/JSON/Markdown 等格式，可离线运行。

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

- 五语言跨文件污点分析，100+ 漏洞类型，Z3 求解器证明可达性
- 依赖按可达性排序匹配 OSV，支持 SBOM/VEX 与自动升级验证
- AI 应用安全：prompt injection、模型输出到 sink、MCP 工具元数据
- 可选 LLM 层支持任意 OpenAI 兼容模型，含本地端点

## 适用场景

- 在 CI 中只对已被证明的发现阻断流水线
- 扫描依赖并判断攻击者数据是否真的到达脆弱函数
- 检测 AI 应用中的 prompt injection 与 MCP 工具隐藏指令
- 对运行中的应用做带认证的授权测试与漏洞复现

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: Frame finds vulnerabilities by **following attacker data through your code**, across functions, files and layers, a
> L58: - **Runs on open models, local or hosted**: an optional LLM layer adds recall for business-logic and authorization 

## 星数曲线

```mermaid
xychart-beta
    title "lambdasec/frame 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 125 --> 146
    line [126, 129, 132, 134, 140, 141, 142, 143, 144, 145, 145]
```

2026-11-18 126 → 2026-12-17 145（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f839d9db445c` · [字段定义](../../DATASET.md)*
