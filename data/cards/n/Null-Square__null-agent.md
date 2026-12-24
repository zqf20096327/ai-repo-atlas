# Null-Square/null-agent

⭐ 37 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Null-Square/null-agent) · [官网](https://nullsquare.net) · 组织维护

**在本地运行的开源 AI 渗透测试 Agent，自带沙箱与 55 个安全工具**

以 Docker Compose 部署的本地优先渗透测试应用：Agent 规划测试方案（可人工审批），在密封沙箱网络中调用 55 个真实安全工具（nmap、sqlmap、nuclei 等）执行测试，对发现逐条复验后才标记为 confirmed，并生成含证据的 PDF/Markdown 报告。提供 Pentest、Code review、Compliance（SOC 2、ISO 27001、NIST CSF 等）三种评估类型，支持定时自动化。接入用户自选模型，无需账号、无遥测；要求仅测试自有系统，通过 DNS 记录或文件验证目标所有权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 沙箱内 55 个安全工具与 108 个测试技能/方法
- 发现需从干净起点复验并保留证据后才确认为 confirmed
- 自带 OWASP Juice Shop 练习靶场，支持内部网络封禁与目标所有权验证
- 接入任意 OpenAI 兼容格式的模型服务，含本地 Ollama

## 适用场景

- 对自己控制的网站、API 和网络做外部渗透测试
- 按 ISO 27001、SOC 2 等控制项做合规差距自查
- 指定 commit 做源码弱点审查并定位到文件与行号
- 结合 NVD/CISA KEV/EPSS 对比自有资产的新披露漏洞

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **It plans the test, attacks your own systems with 55 real security tools in a sealed sandbox,
> L52: |**Pentest**|Tests your websites, APIs and networks from the outside. Connect the source code too, and it reads the
> L111: |**Ollama, vLLM, LM Studio, your own gateway**|Any server that speaks the OpenAI format with streaming and tool ca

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d3ebbf33585b` · [字段定义](../../DATASET.md)*
