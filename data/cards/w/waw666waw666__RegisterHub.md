# waw666waw666/RegisterHub

⭐ 487 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/waw666waw666/RegisterHub) · [官网](https://waw666waw666.github.io/registerhub-demo/) · 个人维护 · 中文 README

**账号自动化注册框架：内置 AI Agent 自动为新站点编写适配器**

基于 Playwright 与纯 Python 标准库的账号生命周期自动化框架，零 Docker、零 Node.js。提供本地 Web 工作台（中英双语、暗色/浅色主题）、内置加密邮箱池（Outlook OAuth2/iCloud/IMAP）与代理池（静态/动态住宅/API 提取源），以及支持 OpenAI/Anthropic 三协议 SSE 流式的内置 AI Agent，含 16 项工具与 5 套技能，可探测 URL、写适配器、试跑并核验。主仓库不带商业站点硬编码，高频平台方案放在 6 个独立派生仓库。另提供 AutoRegister Pro 商业版（多并发、定时补货、打码 API 桥接）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零外部依赖 Web 工作台，本地 SQLite + Windows DPAPI 加密邮箱池
- 内置流式 AI Agent：16 项工具、5 套技能、步级检查点回滚
- 内置代理池与出口 IP 纯净度 S/A/B/C/D 打分
- OpenCV 滑块求解 + CDP 桥接 AdsPower/BitBrowser/本地 Chrome

## 适用场景

- 在授权测试环境中验证网站注册表单流程
- 让 AI Agent 自动为公开测试靶场编写适配器
- 管理邮箱与代理资源池并查看 Token 消耗账本

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  零依赖可视化 Web 工作台 · 全自主流式 AI Agent · 工业级账号自动化注册框架
> L39: 传统自动化脚本往往只有命令行黑框、硬绑死单个网站、或者强依赖一整套 Docker / 第三方收费打码接码平台。**RegisterHub 开源社区版** 把整套生产级工作台做成**零 Docker、零 Node.js、纯 Pyth
> L46: - **真能自主跑通新站的内置流式 AI Agent**：

## 星数曲线

```mermaid
xychart-beta
    title "waw666waw666/RegisterHub 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 381 --> 496
    line [390, 400, 411, 417, 423, 434, 441, 450, 458, 459, 460, 466, 482, 487]
```

2026-11-26 390 → 2026-12-12 487（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `e47a2c674fd0` · [字段定义](../../DATASET.md)*
