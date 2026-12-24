# Null-Square/null-agent

⭐ 37 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Null-Square/null-agent) · [官网](https://nullsquare.net) · 个人维护

**面向安全测试者的本地优先 AI 渗透测试平台**

本地运行的开源安全测试平台，面向单一操作者：自动规划评估阶段，在隔离容器沙箱内运行 nmap、nuclei、sqlmap 等 55 个真实安全工具，覆盖 108 个领域方法论技能。发现项须经独立验证步骤复现证明后才能确认为漏洞，报告附带命令、HTTP 轨迹与源码引用并可本地渲染 PDF。通过 Docker Compose 部署，模型由用户自选接入（OpenAI 兼容接口，需支持流式与工具调用）。真实目标测试前须通过 DNS TXT 记录或验证文件完成所有权验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 沙箱内置 55 个安全工具与 108 个领域方法论技能
- 独立验证门：发现须复现证明方可确认为漏洞
- 支持白盒模式：关联目标源码后进行源码感知测试
- 合规就绪审查：SOC 2、ISO 27001、NIST CSF、PCI DSS、HIPAA、GDPR

## 适用场景

- 对已授权的 Web 目标执行端到端渗透评估
- 关联目标源码进行白盒代码审查
- 为 SOC 2 / ISO 27001 等合规准备做证据审查

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L27: Null AI is a complete, local-first security testing platform built for a single operator. Instead of summarizing sc
> L31: |**Autonomous Pentesting**|Maps the attack surface, enumerates services and endpoints, and tests weaknesses the way
> L90: |**ChatGPT**|Choose **Continue with ChatGPT** to sign in with your ChatGPT plan. *(Workspace admins may need to all

## 星数曲线

```mermaid
xychart-beta
    title "Null-Square/null-agent 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-17", "2026-12-24"]
    y-axis "stars" 36 --> 39
    line [37, 38, 37, 37]
```

2026-11-27 37 → 2026-12-24 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4d7f9f09463e` · [字段定义](../../DATASET.md)*
