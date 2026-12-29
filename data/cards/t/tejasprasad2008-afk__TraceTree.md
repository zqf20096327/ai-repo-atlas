# tejasprasad2008-afk/TraceTree

⭐ 46 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/tejasprasad2008-afk/TraceTree) · [官网](https://tracetree-sigma.vercel.app/) · 个人维护

**运行时行为沙箱：审计不可信 MCP 服务器与 PyPI/npm 包的供应链攻击**

TraceTree（twig）是一个运行时行为审计沙箱：将目标（MCP 服务器、PyPI/npm 包、二进制）放入隔离的 Docker 容器执行，通过 strace 或实验性 eBPF 环形缓冲区追踪系统调用，用 NetworkX、YARA 与时序规则构建进程/文件/网络图，输出 CLEAN/NEEDS_REVIEW/MALICIOUS 三态判定及 JSON/SARIF 行为回执。面向在信任第三方包前需要行为证据的开发者与安全团队。判定规则与 Random Forest 评分标注为实验性，良性脚本约 35% 误报为 NEEDS_REVIEW，strace 可被 TracerPid 检测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Docker 沙箱内 strace/eBPF 系统调用追踪，构建进程/文件/网络图
- 捕获安装期凭据读取、持久化写入与 C2 外连行为
- MCP 服务器审计：stdio/HTTP-SSE 接入，合成与对抗输入探测工具
- 输出 JSON/SARIF 行为回执，不泄露原始系统调用日志

## 适用场景

- 安装 PyPI/npm 包前审计其运行时行为
- 接入第三方 MCP 服务器前检测工具的恶意行为
- CI 流程中拦截供应链攻击可疑包

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: **TraceTree** (`twig`) is a runtime behavioral sandbox for auditing untrusted **MCP servers**, **PyPI/npm packages*
> L55: - **Experimental verdicts:** `CLEAN` / `NEEDS_REVIEW` / `MALICIOUS` rules and the Random Forest score are experimen

## 星数曲线

```mermaid
xychart-beta
    title "tejasprasad2008-afk/TraceTree 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-29"]
    y-axis "stars" 42 --> 47
    line [43, 44, 45, 44, 45, 46, 46]
```

2026-11-30 43 → 2026-12-29 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `693edde4c4d0` · [字段定义](../../DATASET.md)*
