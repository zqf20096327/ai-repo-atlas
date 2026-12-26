# jaredfreellm/ai-key-checker

⭐ 4 · C# · MIT · 推送 2026-12-18 · [GitHub](https://github.com/jaredfreellm/ai-key-checker) · 个人维护

**给需要验证 AI 供应商 API key 的人检查 key 是否有效**

便携式 Windows 工具，通过直接连接供应商 API 验证 AI 提供商的 API key 是否仍有效。使用方式为运行 exe、粘贴或选择 key 文件、点击 Check。无安装器、无遥测、不存储任何数据。构建仅需 Windows 自带的 .NET Framework 4.x 中的 csc.exe，输出到 dist\。限制：仅支持 Windows，需要出站网络连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件便携 exe，无需安装器
- 不存储数据、无遥测
- 支持通过文件或粘贴方式输入 key
- 构建仅需系统自带 csc.exe

## 适用场景

- 批量轮换 API key 后验证其有效性
- 排查 API key 失效导致的调用报错
- 离线整理的 key 清单接入前逐个检查

## 场景标签

 · 领域:开发者工具/API 密钥管理

## 证据(README 行号)

> L7: Portable Windows tool. Checks whether AI provider API keys are still valid. No installer, no telemetry.
> L9: ## Usage

## 星数曲线

```mermaid
xychart-beta
    title "jaredfreellm/ai-key-checker 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 114
    line [104, 80, 4, 4]
```

2026-12-19 104 → 2026-12-26 4（-100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6f89a1e05199` · [字段定义](../../DATASET.md)*
