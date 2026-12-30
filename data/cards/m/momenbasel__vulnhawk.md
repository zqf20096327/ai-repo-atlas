# momenbasel/vulnhawk

⭐ 92 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/momenbasel/vulnhawk) · [官网](https://github.com/marketplace/actions/vulnhawk-security-scan) · 组织维护

**面向开发者的 AI 代码安全扫描器，检测业务逻辑与授权漏洞**

以 LLM 分析替代模式匹配的 SAST 工具：扫描时将同目录相关代码、认证中间件等跨文件上下文注入分析 prompt，用于发现缺失的授权检查、IDOR、输入校验不一致等规则工具无法表达的问题。通过 pip 安装为 CLI，也可作为 GitHub Action 在默认分支基线扫描并增量扫描 PR，结果以 JSON/SARIF/Markdown 输出。支持 7 种语言及 Django、Rails、Laravel 等框架感知分块。定位为 Semgrep/CodeQL 的补充层而非替代；代码块会发送至所配置的 LLM 提供商，除非使用本地 Ollama 后端。许可为 source-available 的 VulnHawk License。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描时注入同目录相关代码与认证模式作为跨文件上下文
- 支持 auth/injection/secrets/config/crypto 五种扫描模式与严重级过滤
- 可接收 SARIF 输入，对其他工具的发现做验证、扩展与攻击链构建
- 支持 Claude Code CLI、Codex CLI、Anthropic/OpenAI API 及本地 Ollama 后端

## 适用场景

- 在 CI 中对每个 PR 做增量安全扫描并将结果上传 Code Scanning
- 查找规则型工具难以表达的授权缺失与 IDOR 类漏洞
- 将 Semgrep/CodeQL 的 SARIF 结果输入做误报验证与关联分析
- 用本地 Ollama 后端对代码做不出网的私有扫描

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L24: VulnHawk analyzes code with AI, and for every piece of code it examines, it includes **related code from elsewhere 
> L31: pip install vulnhawk

## 星数曲线

```mermaid
xychart-beta
    title "momenbasel/vulnhawk 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-10", "2026-12-30"]
    y-axis "stars" 89 --> 93
    line [90, 91, 92, 92]
```

2026-12-01 90 → 2026-12-30 92（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `754b7d0eba50` · [字段定义](../../DATASET.md)*
