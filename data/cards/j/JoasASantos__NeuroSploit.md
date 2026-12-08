# JoasASantos/NeuroSploit

⭐ 1,616 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/JoasASantos/NeuroSploit) · [官网](https://neurosploitai.github.io/) · 个人维护

**给安全团队自主执行渗透测试并产出报告的 Rust 框架**

以 Rust 引擎为核心编排的自主渗透测试工具：指向目标后自动完成侦察、利用链执行、声明验证与报告生成，支持黑盒、白盒、灰盒、主机、AI/LLM、移动、容器等 8 种评估模式。机制上通过多模型交叉投票核验发现、按运行时 MCP 配置切换工具面（230+ 工具），输出 HTML/PDF/SARIF 报告与攻击图。高影响模块（C2、钓鱼、窃取）默认关闭并由操作员检查点管控，仅限授权测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 种评估模式：黑盒/白盒/灰盒/主机/AI/移动/容器/TUI
- 多模型交叉投票核验与线上证据重放验证
- 230+ 工具箱与运行时可切换的 MCP Profiles
- 输出 SARIF 2.1.0 报告、攻击图与可运行 PoC

## 适用场景

- 对授权的 Web 应用/API 执行自动化渗透评估
- 对仓库代码做白盒 SAST 审查并给出 file:line 证据
- 对 APK/IPA 与容器镜像做逆向与 SBOM 扫描
- 评估 LLM 应用的越狱与提示注入风险（OWASP LLM Top 10）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L22: Point it at a target. It runs the security assessment autonomously and hands you a report — recon, exploitation, ch
> L148: `anthropic` · `openai` · `gemini` · `azure` · `xai` · `nvidia_nim` · `deepseek` · `mistral` · `qwen` · `zai` · `mo
> L205: For **authorized** testing only. High-impact modules (C2, phishing, exfiltration) are opt-in and gated by operator

## 星数曲线

```mermaid
xychart-beta
    title "JoasASantos/NeuroSploit 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1498 --> 1626
    line [1508, 1520, 1521, 1524, 1526, 1531, 1534, 1537, 1539, 1545, 1548, 1549, 1550, 1558, 1569, 1573, 1579, 1582, 1588, 1597, 1606, 1609, 1614, 1616, 1616]
```

2026-11-08 1,508 → 2026-12-08 1,616（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `d07a563d6cc4` · [字段定义](../../DATASET.md)*
