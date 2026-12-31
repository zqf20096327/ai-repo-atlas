# Ryze-T/fiora

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Ryze-T/fiora) · 个人维护 · 中文 README

**面向安全审计者的 AI 代码审计 CLI：扫描+判定+证据链出报告**

fiora 是单二进制 CLI 代码审计工具，采用"工具查全、AI 判准、Agent 验实"的三分责任架构：规则通道（87 条三级规则）与语义探索双通道生成候选，AI 做六问反驳式判定，每条发现强制携带逐跳证据链与 PoC。核心闭环不依赖 Agent，`fiora run` 一条命令产出单文件 HTML 审计报告；接入 Agent 工作台后可追加动态验证与结论回填。支持 SARIF 导出与严重度门禁进 CI，状态账本随仓库走可增量复跑。前提是 Node.js ≥22.19；Windows 需走 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双通道候选（规则 + 语义探索）+ 证据链装配 + AI 判定的审计流水线
- 三级验证体系：live-prove / trigger-prove / code-proof + 证伪回填
- SARIF 2.1.0 导出与 `--fail-on` 严重度门禁退出码，可进 CI
- `fiora compose` 将单点发现组合成利用链，`fiora eval` 提供 recall/precision 回归门禁

## 适用场景

- 对代码仓库做漏洞审计并交付带 PoC 的 HTML 报告
- 在 CI 中以 SARIF + 严重度门禁拦截高危发现
- 交给 coding agent 自动走完审计与动态验证闭环
- 以 0day 狩猎模式对已覆盖路径之外做语义深挖

## 场景标签

`代码审查` `网络安全` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **证据挂载式 AI 代码审计 Harness。工具负责查全，AI 负责判准。**
> L16: fiora 是 **Agent 工作台背后的审计引擎**：工具管确定性扫描，AI 管判定，Agent
> L93: **责任三分**：工具·查全（规则通道是下限，同类工具能挖的必须全挖到）；

## 星数曲线

```mermaid
xychart-beta
    title "Ryze-T/fiora 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-31"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-12-02 15 → 2026-12-31 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `768e310fc733` · [字段定义](../../DATASET.md)*
