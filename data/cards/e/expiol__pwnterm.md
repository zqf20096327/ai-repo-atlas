# expiol/pwnterm

⭐ 73 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/expiol/pwnterm) · [官网](https://pwnterm.sh) · 个人维护 · 中文 README

**终端里的红队授权安全评估 agent，本地 SQLite 攻击图记忆**

面向授权渗透测试与红队工作的 CLI agent：以 SQLite（platform.db）持久化主机、路由、多角色身份、假设与 FTS5 HTTP 流量形成攻击记忆，支持 pwnterm resume 续接。默认挂载 15 个核心工具，按需加载 80 个内置原语并可经用户 [y/N] 确认安装缺失 CLI。模型声明须经 7 个确定性验证 oracle 复核后才算验证。含作用域/代理熔断、零 MITM Chrome 抓包、macOS Seatbelt/Linux bubblewrap 沙箱与报告导出。要求 Go 1.26+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 混合攻击记忆：FTS5 索引 HTTP 流量与 JSONL rollout、asciinema 录制
- 7 个确定性验证 oracle（bola-diff、oast-callback 等）与离线可验证 proof 胶囊
- 默认 15 核心工具、按需加载 80 内置原语，插件/工具安装需实时确认
- 作用域与代理层熔断：隧道断开立即切断流量

## 适用场景

- 授权渗透测试中持续记录主机、路由与多角色身份假设
- 漏洞赏金项目内按 RoE 作用域约束执行验证与出报告
- 配合 ffuf/nuclei/nmap 等外部扫描器提炼与复核发现

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  Red-team and authorized security assessment agent for your terminal.
> L45: 1. **Launch `pwnterm`** — Pick any model provider (DeepSeek, Claude, OpenAI, Gemini, Ollama/vLLM, or any compatible

## 星数曲线

```mermaid
xychart-beta
    title "expiol/pwnterm 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2027-01-01"]
    y-axis "stars" 68 --> 74
    line [69, 70, 72, 73, 73]
```

2026-12-18 69 → 2027-01-01 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1f932beadaf4` · [字段定义](../../DATASET.md)*
