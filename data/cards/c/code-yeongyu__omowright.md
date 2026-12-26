# code-yeongyu/omowright

⭐ 24 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/code-yeongyu/omowright) · 个人维护

**为 AI agent 设计的类 Playwright 浏览器自动化库**

提供 Playwright 形状的浏览器 API（page.goto、locator、mouse.wheel 等），底层以 CDP 管道传输驱动 Chromium，无监听端口。读取端以带 ref 的无障碍快照为主，compactSnapshot 去除重复 ref 映射以降低 token 占用；支持快照 diff 与按关键词过滤。面向滚动加载场景提供 collectWhileScrolling 网络采集、wheel 事件滚动等原语；另有 data-sensitive 敏感文本脱敏、CAPTCHA 辅助、飞行记录器与人类接管等 agent 辅助功能。需自行提供 Chromium 路径。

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

- Playwright 形状的 API，无需在提示词中教模型新词汇
- compactSnapshot 与 diff/find 快照降低上下文 token 占用
- collectWhileScrolling 滚动采集网络 JSON 数据，自动判断停止
- connectPipe 经 --remote-debugging-pipe 驱动浏览器，无 TCP 端口

## 适用场景

- 让 AI agent 在浏览器中执行 goto、点击、填表等操作
- 采集滚动加载页面的列表数据（经网络响应读取 JSON）
- 在 agent 上下文中输出低 token 的页面快照
- 处理登录、OTP、验证码等需要人工或辅助介入的页面

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: Playwright-shaped browser automation for AI agents. The API a model already
> L31: 3. **CDP underneath, never on top.** Every method is a thin wrapper over CDP
> L32:  calls. The model writes Playwright; the library speaks the protocol.

## 星数曲线

```mermaid
xychart-beta
    title "code-yeongyu/omowright 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-26"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 23, 24, 24]
```

2026-11-27 20 → 2026-12-26 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `04cd29b1b8a7` · [字段定义](../../DATASET.md)*
