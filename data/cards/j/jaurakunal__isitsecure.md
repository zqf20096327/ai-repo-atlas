# jaurakunal/isitsecure

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/jaurakunal/isitsecure) · [官网](https://jaurakunal.github.io/isitsecure/) · 个人维护

**给非安全背景开发者的 Web 应用安全扫描器：一条命令跑 SAST+DAST+AI 审查**

面向发布 Web 应用的开发者与 vibe coders 的命令行安全扫描工具，单条命令运行 42 个规则扫描器（deep 深度 45 个），覆盖 SAST 静态分析、DAST 动态测试（19 个 DAST + 8 个特殊 DAST）与 18 个 SAST 扫描器。LLM 代码审查与 AI 修复生成为可选功能，需 API key；无 key 时全部规则扫描器可用。SAST 发现可自动生成针对性 DAST 测试，LSP 用于校验/压制误报。需 Python 3.11+ 与 git，通过安装脚本或 git clone 安装，未发布 PyPI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 42 个规则扫描器（deep 达 45 个），SAST+DAST 单命令运行
- SAST 发现自动生成针对性 DAST 测试做交叉验证
- AI 修复生成输出 unified diff 的 Markdown 修复计划
- 五种扫描模式含带凭据的认证扫描（IDOR/BOLA/越权）

## 适用场景

- 上线前对 Web 应用做一条命令的安全检查
- 扫描源码找出缺失鉴权的路由与泄露的密钥
- 对已登录后的受保护接口做 IDOR/越权测试
- 让 AI 生成修复补丁粘贴到编辑器应用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: AI-powered security scanner for modern web apps. SAST + DAST + LLM code review in a single scan.
> L28: isitsecure runs **42 rule-based scanners by default** — up to **45 with `--depth deep`** — (plus optional AI code r
> L32: - **LLM Code Review** — uses AI to find business logic flaws that pattern matchers can't detect
> L84: |`pip install -e ".[llm]"`|Adds LLM code review, triage, and AI fixes (requires an API key)|

## 星数曲线

```mermaid
xychart-beta
    title "jaurakunal/isitsecure 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-15", "2026-12-16", "2026-12-30", "2026-12-31"]
    y-axis "stars" 43 --> 49
    line [44, 46, 47, 48, 47, 47]
```

2026-12-02 44 → 2026-12-31 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `626251ff8f5e` · [字段定义](../../DATASET.md)*
