# emergentai/factlock

⭐ 4 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/emergentai/factlock) · [官网](https://factlock.shedcloud.app) · 组织维护

**每次提交用 LLM 全仓审计的开发者 CI 工具**

嵌入 CI 的全仓库 LLM 审计工具：用户以 Markdown 写检查规则（安全扫描、API 审计、文档漂移、Semgrep/CodeQL 告警分诊），工具对每个文件调用一次模型，将答案按模型实际读取的文件哈希缓存，后续提交仅在相关文件变更时重新询问，从而降低重复成本。输出 PR 置顶评论、diff 标注与 SARIF，支持豁免与基线管理。状态存于单个 SQLite 文件，无运行时依赖。默认运行于 Claude Code，也支持 Claude API 与任意 OpenAI 兼容 API。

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

- 答案按模型读取的文件哈希缓存，仅在输入变更时重新调用
- 每类检查为可编辑的 Markdown 规则文件，pattern 正则类检查不消耗 LLM
- 输出 PR 置顶评论、diff 标注与 SARIF 上传至 code scanning
- 带豁免/基线机制，含 owner、原因与过期日期

## 适用场景

- 每次提交对整个仓库做安全漏洞检查
- 检查每个 API 端点的鉴权、校验与限流
- 检测文档与代码的漂移
- 对静态分析器告警做一次性真/误报分诊

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: factlock makes the whole-repo audit the cheap part. You write a check in plain English: a security sweep, an audit 
> L29: - **Findings show up where you work.** One sticky PR comment with what this change introduced and fixed, annotation
> L30: - **A hard budget, on your own key.** One cap per run, shared by parallel workers. Runs on Claude Code (default), t

## 星数曲线

```mermaid
xychart-beta
    title "emergentai/factlock 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b0aff93da513` · [字段定义](../../DATASET.md)*
