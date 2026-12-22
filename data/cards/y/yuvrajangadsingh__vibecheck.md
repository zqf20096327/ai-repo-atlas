# yuvrajangadsingh/vibecheck

⭐ 29 · TypeScript · NOASSERTION · 推送 2026-11-16 · [GitHub](https://github.com/yuvrajangadsingh/vibecheck) · [官网](https://www.npmjs.com/package/@yuvrajangadsingh/vibecheck) · 个人维护

**为 JS/TS 与 Python 开发者检测 AI 生成代码坏味道的 lint CLI**

一个面向 JS/TS 与 Python 代码库的静态检查 CLI，内置 40 条规则检测 AI 生成代码常见模式：硬编码密钥、空 catch、`as any`、虚构 import、模板化注释等，覆盖安全、错误处理、代码质量、AI 特征与框架五类。零配置、无需 API key、本地运行；支持 npx 直接执行与 Bun 构建的独立二进制；提供 slop score 按校准语料分位打分、diff/staged 模式只报改动引入的发现，并支持 GitHub Actions 注解与 SARIF 输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40 条规则检测 AI 代码特征（虚构 import、模板化注释、stub 函数等）
- slop score 按校准语料中位数定标，校准清单随包发布、可复现重算
- diff/--staged/--diff-stdin 模式只报改动引入的发现
- 输出 GitHub Actions 注解、SARIF 2.1.0 与徽章

## 适用场景

- 在 CI 中用 --fail-on/--min-score 拦截 AI 生成代码引入的问题
- 对代码库整体生成 slop score 并追踪漂移
- 用独立二进制在无 Node.js 环境扫描 Python 代码库

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L5: **40 rules for catching AI-generated code smells.** ESLint for AI slop.
> L22: AI coding tools generate code that *works* but cuts corners. Empty catch blocks, hardcoded secrets, `as any` everyw
> L24: vibecheck catches these patterns with zero config, zero API keys, zero cost. Runs locally, stays fast.

## 星数曲线

```mermaid
xychart-beta
    title "yuvrajangadsingh/vibecheck 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-12", "2026-12-18", "2026-12-22"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-23 27 → 2026-12-22 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `49ffd761b144` · [字段定义](../../DATASET.md)*
