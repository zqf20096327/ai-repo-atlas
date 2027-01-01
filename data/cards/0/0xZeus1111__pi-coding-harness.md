# 0xZeus1111/pi-coding-harness

⭐ 7 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/0xZeus1111/pi-coding-harness) · [官网](https://www.npmjs.com/package/pi-coding-harness) · 个人维护 · 中文 README

**给 pi 等 coding agent 的质量闸门模板**

一套装到项目里的 harness 模板，把 AI coding agent 的交付口径收敛为机器判定：deliver.sh 退出码 0 是完成的唯一标准。机制包括 TDD 红灯先行闸门、两道人工审批留痕、tool_call 当场拦截禁区命令、qa/code-reviewer 只读子代理交叉验证、踩坑记忆自动注册检测命令。语言无关，验证矩阵只认命令加退出码。前提为目标项目是 git 仓库且 pi ≥1.5.2，零第三方依赖，MIT 许可，带 52 组验收测试并自应用于本仓库。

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

- deliver.sh 六道闸门收口，退出码 0 为完成唯一口径
- 禁区命令在 tool_call 当场拦截，未答复审批前源码不可编辑（HC-GATE）
- 踩坑记忆：检测命令自动注册进验证矩阵，同类问题复发即构建失败
- 换语言不换机制：Shell/Go/JS 项目跑同一套闸门

## 适用场景

- 防止 coding agent 虚报完成、绕过流程
- 团队要求 AI 改码必须先写失败测试并经人工审批
- 跨会话积累踩坑记忆避免同类 bug 反复出现

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: **模型定上限，harness 定下限。** 你控制不了前者，但造得出后者——更强的模型不会不翻车，只会把车翻得更隐蔽；而交付里真正值钱的信任，长在下限这一侧。本模板把下限铸成机器判定：`deliver.sh` 退出码 0 是"完
> L32: |**约束规避**：嫌流程慢就绕过去，还编出理由|禁区命令在 `tool_call` 当场拦截；待确认清单没逐条给你答复，源码文件根本不让编辑（HC-GATE）|
> L40: - **换语言，不换机制**：验证矩阵只认"命令 + 退出码"，引擎被 `lang-neutral` 闸门断言不得嵌任何工具链命令；Shell、Go、JS 项目跑的都是同一套

## 星数曲线

```mermaid
xychart-beta
    title "0xZeus1111/pi-coding-harness 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-12-18 4 → 2027-01-01 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4cfcdb85152b` · [字段定义](../../DATASET.md)*
