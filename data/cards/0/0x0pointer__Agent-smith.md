# 0x0pointer/Agent-smith

⭐ 174 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/0x0pointer/Agent-smith) · [官网](https://discord.gg/Pg6gBbr2Vj) · 组织维护

**给渗透测试人员的 LLM 驱动自动化渗透框架**

以 Docker 隔离运行的渗透测试平台：内置 50+ 安全工具（nmap、nuclei、Kali、Metasploit）与 35+ 技能（Web、API、云、AD、AI/LLM 红队等），LLM 负责方法串联与攻击生成，输出带证据的发现、Burp PoC、PDF 报告、补丁与 CVE 请求包。平台提供仪表盘、四步扫描向导、并行扫描、人工介入或全自主模式、扫描记忆与训练数据蒸馏。需 Docker Desktop、Poetry 及一个 LLM 客户端，仅限授权测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 沙箱化工具，每个扫描器运行在独立 Docker 容器
- 35+ 可串联技能，覆盖 AI/LLM 红队、云、AD、容器等
- 每个发现绑定存储证据并通过审核门，附覆盖矩阵
- 支持按扫描选择 LLM，含本地 GPU 模型

## 适用场景

- 对授权目标执行从侦察到报告的完整渗透测试
- 基于 OWASP LLM Top 10 对 AI 端点做红队测试
- 白盒审查源码并在真实目标上验证发现
- 将扫描数据蒸馏为本地模型

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The pentest framework built for the tester who wants to think, not babysit.**
> L46: - **Full pentests, black-box or white-box.** Recon → exploitation → post-exploitation, at four depths from *Recon* 
> L54: - **Sandboxed tools.** Every scanner runs in a Docker container: 50+ tools across nmap, nuclei, Kali and Metasploit

## 星数曲线

```mermaid
xychart-beta
    title "0x0pointer/Agent-smith 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 158 --> 175
    line [159, 160, 161, 162, 166, 167, 168, 169, 171, 172, 173, 174]
```

2026-12-01 159 → 2026-12-30 174（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `aa34f313d9ff` · [字段定义](../../DATASET.md)*
