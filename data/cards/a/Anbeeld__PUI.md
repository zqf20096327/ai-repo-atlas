# Anbeeld/PUI

⭐ 19 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Anbeeld/PUI) · [官网](https://anbeeld.com/projects/pui) · 个人维护

**给 Pi 编码 agent harness 加装桌面/浏览器 UI 的一键组装层**

PUI 是一个安装与组装脚本层，将 Pi coding agent harness 与其生态中的开源组件组合为 Windows、macOS 桌面应用或浏览器/PWA 形态的 AI 工作区。功能包括子代理并行任务、/goal 目标模式、免 API key 的网页搜索、Playwright 浏览器自动化、后台命令任务、多订阅账号切换与用量查看等。PUI 自身不含常驻服务，不维护 Pi 分支，通过 stack.json 固定组件版本并做补丁校验与回滚。需自备 Node.js、Git、Chrome 等前置依赖。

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

- 一键脚本安装，本地构建桌面应用或以浏览器/PWA 运行
- 子代理并行（Explore/Research/Worker）与 /goal 会话目标模式
- 免 API key 的匿名网页搜索与 Playwright 无头 Chrome 自动化
- 固定版本组合，更新失败自动回滚到上一认证版本

## 适用场景

- 为 Pi coding agent 提供桌面或浏览器界面
- 在编码会话中并行委派代码探查与资料检索任务
- 为会话设定目标并让模型自查证据后判定完成
- 在多个订阅账号间切换并查看各提供商用量与限额

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: PUI turns the vanilla Pi harness into a modern AI workspace for Windows, macOS or your browser, similar to Claude Co
> L7: Pi is a great harness, one of the most efficient on the market. But it's minimalistic by nature, so you don't get a 
> L114: PUI is a setup and composition layer built on the work of other open-source projects. Its runtime capabilities com

## 星数曲线

```mermaid
xychart-beta
    title "Anbeeld/PUI 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 13 --> 20
    line [14, 18, 19]
```

2026-12-25 14 → 2026-12-27 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `19a50a99ce01` · [字段定义](../../DATASET.md)*
