# tejasprasad2008-afk/TraceTree

⭐ 46 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/tejasprasad2008-afk/TraceTree) · [官网](https://tracetree-sigma.vercel.app/) · 个人维护

**在 Docker 沙箱中审计不可信包/MCP 服务器的运行时行为检测工具**

TraceTree（命令名 cascade-analyze）将 PyPI/npm 包、MCP 服务器或二进制放入隔离的 Docker 容器执行，通过 strace 或实验性 eBPF 环形缓冲区追踪 syscall，用 NetworkX 构建进程/文件/网络图并结合 YARA 与时序规则，输出 CLEAN/NEEDS_REVIEW/MALICIOUS 三态判定及 JSON/SARIF 行为回执。面向需要在安装或执行前审计供应链风险的开发者。作者自述判定规则与 Random Forest 评分为实验性，良性脚本约 35% 被判 NEEDS_REVIEW。许可为 BSL 1.1，非生产用途免费，2029 年 9 月转 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Docker 沙箱 + strace/eBPF 追踪 syscall 并构建进程/文件/网络图
- 捕获安装期凭据读取、持久化写入与 C2 外联行为
- MCP 服务器审计：stdio/HTTP-SSE 连接并用合成与对抗输入探测工具
- 导出不泄露原始日志的 JSON/SARIF 行为回执

## 适用场景

- 安装陌生 PyPI/npm 包前先在沙箱里跑一遍看行为
- 接入第三方 MCP 服务器前审计其工具行为
- 给仓库配置安装钩子做持续行为监控

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: **TraceTree** (`cascade-analyze`) is a runtime behavioral sandbox for auditing untrusted **MCP servers**, **PyPI/np
> L55: - **Experimental verdicts:** `CLEAN` / `NEEDS_REVIEW` / `MALICIOUS` rules and the Random Forest score are experimen

## 星数曲线

```mermaid
xychart-beta
    title "tejasprasad2008-afk/TraceTree 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-27"]
    y-axis "stars" 42 --> 47
    line [43, 44, 45, 44, 45, 46, 46]
```

2026-11-28 43 → 2026-12-27 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `1edc4250cfe0` · [字段定义](../../DATASET.md)*
