# soyenriquerocha/cyber-neo

⭐ 307 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/soyenriquerocha/cyber-neo) · [官网](https://tododeia.com) · 个人维护

**Claude Code 内运行的网络安全审计 agent，扫描项目漏洞并生成报告**

以 Claude Code skill 形式运行的 cybersecurity 分析 agent：对指定项目执行 7 阶段安全审计，覆盖 11 个安全域（SAST、认证授权、加密、密钥泄露、SCA、Web、供应链、CI/CD、Docker、错误处理、日志），映射 OWASP 2025 Top 10 与 CWE Top 25，输出带 CVSS 对齐分级的 Markdown 报告到桌面。核心机制为 SKILL.md 编排提示词 + 14 个参考模式文件 + 两个零依赖 Python 批量脚本；可选集成 Semgrep/Trivy/Gitleaks 等外部工具；执行 5 个并行子代理，遵循只读约束，不修改目标项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个安全域扫描，覆盖 OWASP 2025 Top 10 与 CWE Top 25
- 60+ 正则密钥检测模式与 10 个包管理器的锁文件检查
- 5 个并行子代理分析，按项目规模分三级扫描策略
- 只读铁律：不修改/不执行/不安装，仅写报告文件

## 适用场景

- 上线前对项目做一次整体安全审计
- 检查仓库中泄露的 API 密钥与硬编码凭据
- 审计 CI/CD 工作流与 Docker 配置的安全问题
- 无安全背景的开发者获取可执行的修复建议

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L20: **Cyber Neo** is a comprehensive cybersecurity analysis agent that runs inside Claude Code. Point it at any project
> L176: Cyber Neo is built as a Claude Code **skill** — a markdown-based prompt that orchestrates Claude's analysis capabi

## 星数曲线

```mermaid
xychart-beta
    title "soyenriquerocha/cyber-neo 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-17", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 303 --> 308
    line [304, 305, 306, 307, 307]
```

2026-12-12 304 → 2027-01-02 307（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `397ca9f90019` · [字段定义](../../DATASET.md)*
