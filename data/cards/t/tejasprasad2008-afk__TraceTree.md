# tejasprasad2008-afk/TraceTree

⭐ 46 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/tejasprasad2008-afk/TraceTree) · [官网](https://tracetree-sigma.vercel.app/) · 个人维护

**在 Docker 沙箱中审计不可信 MCP 服务器/PyPI/npm 包的运行时行为分析工具**

TraceTree（命令 cascade-analyze）在隔离的 Docker 容器中运行待审计目标，通过 strace 或实验性 eBPF 环形缓冲区追踪系统调用，构建进程/文件/网络图（NetworkX + YARA + 时序规则），输出 CLEAN/NEEDS_REVIEW/MALICIOUS 三态判定与 JSON/SARIF 行为回执。面向在信任前审计供应链攻击的开发者与安全团队。README 明确声明判定规则与 Random Forest 评分为实验性，良性脚本误报率约 35%，strace 可被目标检测到，eBPF 仅在 Linux aarch64 验证。许可证为 BSL 1.1，2029 年 9 月 16 日自动转为 Apache 2.0。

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

- 沙箱内 syscall 追踪（strace / 实验 eBPF）并构建进程、文件、网络图
- 检测安装/运行期的凭证读取、持久化写入与 C2 外连
- MCP 服务器审计：stdio/HTTP-SSE 连接并用合成与对抗输入探测工具
- 输出 JSON/SARIF 行为回执，不泄露原始 syscall 日志

## 适用场景

- 安装新 PyPI/npm 包前检测凭证窃取与 C2 行为
- 接入第三方 MCP 服务器前审计其工具行为
- 对可疑二进制做沙箱内运行时取证并导出回执

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: **TraceTree** (`cascade-analyze`) is a runtime behavioral sandbox for auditing untrusted **MCP servers**, **PyPI/np
> L55: - **Experimental verdicts:** `CLEAN` / `NEEDS_REVIEW` / `MALICIOUS` rules and the Random Forest score are experimen

## 星数曲线

```mermaid
xychart-beta
    title "tejasprasad2008-afk/TraceTree 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 42 --> 47
    line [43, 44, 45, 44, 45, 46, 46]
```

2026-11-26 43 → 2026-12-25 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `f6f9a99825d1` · [字段定义](../../DATASET.md)*
