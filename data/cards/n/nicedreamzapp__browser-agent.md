# nicedreamzapp/browser-agent

⭐ 32 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nicedreamzapp/browser-agent) · [官网](https://youtu.be/SIuMNa2k6Wc) · 个人维护

**让 AI 代理在后台标签页使用你已登录的真实浏览器**

由两部分组成：broker 是运行于 Mac/Windows/Linux 的本地代理程序，占有浏览器调试端口 9222，为每个代理分配独立后台标签页（lease 机制），检测真人输入时拒绝代理操作，任务结束关闭其打开的标签；agent（agent.py）运行在 Apple Silicon Mac 上，使用本地模型执行英文任务指令，在浏览器与 shell 中完成操作，不调用云端 API。broker 兼容任何使用 CDP 的浏览器自动化工具。安装方式为一行脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- broker 为每个代理分配独占标签页租约，任务结束自动关闭
- 检测真实键鼠输入，用户操作期间代理在该标签页的操作被拒绝
- 本地模型驱动，无云端 API 参与
- 兼容 Playwright、browser-use、chrome-devtools-mcp 等 CDP 工具

## 适用场景

- 让代理代为处理已登录网站的表单填写、邮箱整理等事务
- 多个 AI 代理共享一个浏览器且互不干扰
- 代理在后台标签页工作时不占用前台屏幕

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L29: It has two parts. **The broker** runs quietly in the background and gives every agent its own tab, kept apart from 
> L78: To run the agent itself on an Apple Silicon Mac, first set up the local model server from claude-code-local, then r
> L93: The repo is two pieces built to work together. **The agent** (`agent.py`): you type a task in plain English, a mode

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/browser-agent 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-12-03 30 → 2027-01-02 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `8abb132aac7a` · [字段定义](../../DATASET.md)*
