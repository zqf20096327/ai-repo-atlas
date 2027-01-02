# NAMAN-VERMA-02/wirecheck

⭐ 20 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/NAMAN-VERMA-02/wirecheck) · [官网](https://pypi.org/project/wirecheck/) · 个人维护

**审计 AI 编码代理产出的 Python 静态检查工具**

针对 Python 仓库的静态检查工具，核验 AI 编码代理报告的完成状态：虚构的方法与依赖、被签名变更破坏的调用方、未注册的模块、被削弱或未实际运行的测试等，共 29 条规则分 6 族。不调用模型、无 API key、零依赖，代码只解析不执行。以 Claude Code hook、MCP 服务器、pre-commit、GitHub Action 等形式接入，并读取本地会话日志统计测试真实运行情况。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 29 条规则分 6 族：存在性、接口、接线、诚实性、声明、风格
- Claude Code hook 对'All tests pass'声明给出 backed/unbacked/contradicted 判定
- 无模型调用、零依赖，代码只解析不执行
- 提供 MCP 服务器四个工具（check/context/contracts/lookup）

## 适用场景

- 在 Claude Code/Gemini CLI/Cursor 中每次编辑后自动检查代理改动
- CI 中以 GitHub Action 检查 AI 代理的 pull request 并上传 SARIF
- 统计本地会话日志核验代理是否真的跑了测试

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L7: **Your coding agent says "Done. All tests pass." wirecheck checks whether that is true, and whether the new code is 
> L9: No model calls, no API key, no dependencies. Your code is parsed, never executed.

## 星数曲线

```mermaid
xychart-beta
    title "NAMAN-VERMA-02/wirecheck 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 13
    line [6, 8, 12, 12]
```

2026-12-26 6 → 2027-01-02 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1578f825d21a` · [字段定义](../../DATASET.md)*
