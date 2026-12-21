# davidalami/VulnMapAI

⭐ 34 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/davidalami/VulnMapAI) · 个人维护

**给渗透测试者用 LLM 生成可读漏洞报告的 nmap 扫描工具**

将 nmap 网络扫描与 OpenAI 兼容的 LLM 端点结合：自动发现并扫描主机，对照 OSV/NVD/GitHub advisory 等公开来源核验 CVE，再由模型生成带出处的漏洞报告与利用建议；利用候选经 Baseten 决策模型排序，执行需 --authorize-module 显式授权且限版本确认的模块白名单。集成 Metasploit 搜索验证，支持多进程扫描、交互式对话模式，并提供 coding agent 的 skill 安装入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- nmap 扫描 + OpenAI 兼容端点（vLLM/Ollama/LocalAI/LM Studio 可自托管）
- CVE 经 OSV/NVD/GitHub advisory 查证后才允许写入报告并附来源 URL
- Baseten mammoth 决策模型对利用候选排序，执行需 --authorize-module 显式授权
- 交互式 attack> 对话模式与 Claude Code/Cursor/Codex skill 集成

## 适用场景

- 对 HackTheBox/TryHackMe 靶机自动扫描并生成漏洞报告
- 扫描结果中核验 CVE 并获取带出处的利用建议
- 用自然语言驱动扫描与交互式评估

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2: VulnMapAI combines the power of nmap’s detailed network scanning with the natural language processing capabilities o
> L35: Before the model writes a report, VulnMapAI looks up the service against public advisory sources. The model is told

## 星数曲线

```mermaid
xychart-beta
    title "davidalami/VulnMapAI 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-22 34 → 2026-12-21 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e2427ab6c2c5` · [字段定义](../../DATASET.md)*
