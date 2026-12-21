# code-yeongyu/omowright

⭐ 24 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/code-yeongyu/omowright) · 个人维护

**为 AI agent 提供类 Playwright 浏览器自动化接口的库**

面向构建浏览器 agent 的开发者提供 Playwright 形状的 API（page.goto/locator/mouse.wheel 等），底层通过 CDP over 管道驱动 Chromium。核心机制包括带 ref 的可访问性快照、compactSnapshot 与 diff/find 缩减上下文占用、滚动时经网络抓取 JSON 列表数据、data-sensitive 标记脱敏、CAPTCHA 辅助与 OCR、飞行记录器（jsonl/HAR/截图）及人工接管接口。需自备 Chromium，Linux 需 util-linux/BusyBox 的 flock。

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

- Playwright 形状 API，模型无需新词汇即可调用
- 快照 diff/find 与 compactSnapshot 降低上下文 token 占用
- createNetworkSnoop + collectWhileScrolling 在滚动中收集接口数据
- zero-port 管道传输 CDP，被驱浏览器不开放 TCP 端口

## 适用场景

- 为 LLM agent 提供浏览器操作工具层
- 让 agent 采集无限滚动页面的列表数据
- agent 自动化中隐藏密码与敏感页面文本
- 记录失败运行的完整时间线以便排查

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Playwright-shaped browser automation for AI agents. The API a model already
> L22:  any other browser API, so OmOWright keeps the Playwright shape:
> L31: 3. **CDP underneath, never on top.** Every method is a thin wrapper over CDP

## 星数曲线

```mermaid
xychart-beta
    title "code-yeongyu/omowright 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-21"]
    y-axis "stars" 17 --> 25
    line [18, 19, 20, 21, 22, 23, 24, 24]
```

2026-11-22 18 → 2026-12-21 24（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4ea84f79953d` · [字段定义](../../DATASET.md)*
