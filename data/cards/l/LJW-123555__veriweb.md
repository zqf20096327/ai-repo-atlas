# LJW-123555/veriweb

⭐ 3 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/LJW-123555/veriweb) · 个人维护 · 中文 README

**给 AI agent 用的 CTF web 漏洞验证 CLI，附硬证据判定**

面向人类与 AI agent 的可验证 CTF web 渗透 CLI：提供 20 个 MCP 工具与 10 个技能 playbook，覆盖 SQL 注入、LFI、命令注入、XSS、SSRF、文件上传/下载、CSRF 等检测类别。核心机制是每个判定都有硬证据谓词（如命令输出、回读 echo、时延阈值），返回结构化 hit/evidence 而非猜测，另提供自测（13/13 内置靶场）、预算控制与 patterns.json 无代码扩展。零第三方依赖，仅 Python 3.10+ 标准库，pip 安装或源码运行，内建 MCP server 可接入主流客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个 MCP 工具，每个判定附带硬证据谓词
- 10 个技能 playbook 以 Prompts/Resources/ctf_skill 三种方式暴露
- 零第三方依赖，pip 安装即含 MCP server
- 自测在内置靶场进程内运行，无需网络

## 适用场景

- 把验证工具注册给 agent，使其对注入成功与否给出结构化判定而非猜测
- CTF 比赛中按预算跑全流程检测，首个验证命中即停
- 对自有靶场（pikachu、DVWA、bWAPP 等）做参数化端点的证据驱动扫描
- 在离线考试虚拟机中无需联网运行检测器自测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L78: This is the point. Register `veriweb` as a tool provider and your agent stops guessing:
> L28: `veriweb` exists to remove the guessing. It is not another payload generator — it's the **verification layer** unde

## 星数曲线

```mermaid
xychart-beta
    title "LJW-123555/veriweb 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `576306f99f8e` · [字段定义](../../DATASET.md)*
