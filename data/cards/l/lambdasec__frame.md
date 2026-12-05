# lambdasec/frame

⭐ 141 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/lambdasec/frame) · [官网](https://lambdasec.github.io/) · 组织维护

**面向开发者的开源 SAST 扫描器：一处覆盖代码、依赖、密钥与 AI 调用**

基于数据流追踪与求解器（分离逻辑引擎，Z3）验证的静态应用安全测试工具，扫描范围覆盖五种语言的代码、11 个生态的依赖可达性、密钥（含 git 历史）、IaC（Kubernetes/Dockerfile/Terraform/CloudFormation）、容器镜像与 AI 应用（提示注入、MCP）。每条发现以求解器证明而非模式匹配，修复可通过可运行测试验证。通过 pip 安装，可离线运行；可选 LLM 层支持任意 OpenAI 兼容端点，规则与公告以公开数据集形式发布。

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

- 数据流跨文件追踪，发现由 Z3 求解器证明，附带可运行复现测试
- 扫描代码、依赖、密钥、IaC、容器与 AI 调用（提示注入、MCP 元数据）
- 可选 AI 层适配任意 OpenAI 兼容模型（本地或托管），用于检测增强、分诊与修复建议
- 规则包与公告库作为版本化公开数据集发布，支持气隙环境锁定

## 适用场景

- 在 CI 中只对求解器证明的发现执行失败阻断
- 按可达性排查依赖漏洞并自动升级、重新锁定
- 检测授权缺失、业务逻辑缺陷与 git 历史中的密钥泄漏
- 扫描 AI 应用中的提示注入与 MCP 工具元数据攻击

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: Frame finds vulnerabilities by **following attacker data through your code**, across functions, files and layers, a
> L34: - **Runs on open models, local or hosted**: an optional LLM layer adds recall for business-logic and authorization 
> L40: pip install "frame-security[scan]"

## 星数曲线

```mermaid
xychart-beta
    title "lambdasec/frame 星数(近 17 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 41 --> 150
    line [50, 51, 52, 83, 105, 109, 110, 116, 120, 123, 126, 129, 132, 134, 140, 141, 141]
```

2026-10-31 50 → 2026-12-05 141（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `82b553451c6a` · [字段定义](../../DATASET.md)*
