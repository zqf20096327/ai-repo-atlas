# Anbeeld/PUI

⭐ 19 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Anbeeld/PUI) · [官网](https://anbeeld.com/projects/pui) · 个人维护

**给 Pi 编码 agent 装上桌面/Web 工作区界面的一键组装层**

PUI 是围绕 Pi coding agent 的安装与组装层：一条命令在 Windows/macOS/Linux 上安装并固定版本组合 Pi 运行时、本地 Web 服务器与桌面应用（或浏览器/PWA 形态），额外提供子代理并行、/goal 目标模式、免 API key 的网页搜索、Playwright 浏览器自动化、后台任务、多 OAuth 账号切换与用量查看。自身不驻留服务、不维护 Pi 分支，通过版本锚定的补丁与哈希校验管理配置，更新失败可回滚。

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

- 一键安装并固定版本组合 10 个上游开源组件，支持 Desktop/Web/PWA 三种形态
- Explorer/Worker 子代理并行执行读写分离的后台任务
- 免 API key 的匿名 Exa/DuckDuckGo 搜索与 Playwright 无头 Chrome 自动化
- 更新前等待会话空闲、失败自动回滚，卸载保留用户数据

## 适用场景

- 为 Pi 编码 agent 配置桌面应用或浏览器界面
- 在本地并行派发只读探查与文件编辑等后台子任务
- 为编码会话设定目标并由模型自动核验完成状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: PUI turns the vanilla Pi harness into a modern AI workspace for Windows, macOS or your browser, similar to Claude Co
> L7: Pi is a great harness, one of the most efficient on the market. But it's minimalistic by nature, so you don't get a 
> L114: PUI is a setup and composition layer built on the work of other open-source projects. Its runtime capabilities com

## 星数曲线

```mermaid
xychart-beta
    title "Anbeeld/PUI 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 13 --> 20
    line [14, 18, 19, 19]
```

2026-12-25 14 → 2026-12-31 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9b6d3c86ee3b` · [字段定义](../../DATASET.md)*
