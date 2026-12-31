# idan-rubin/browserclaw

⭐ 84 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/idan-rubin/browserclaw) · 个人维护

**为 AI agent 提供基于文本快照与 ref 定位的浏览器操作库**

TypeScript 编写的 npm 库，将网页转为带编号 ref 的文本快照，模型读取后选择 ref，库通过 Playwright locator 将其解析为唯一元素并执行点击、输入等操作。定位为浏览器工具而非完整 agent：不调用 LLM、不内置决策循环，由使用者的代码掌控推理流程。文本快照相较截图消耗更少 token，且无需视觉模型。内置私网地址阻断、密码字段脱敏、ref 失效即报错等机制，需 Node.js 22+ 与已安装的 Chromium 系浏览器。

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

- 页面转带编号 ref 的文本快照，ref 经 Playwright locator 确定性解析到单一元素
- 库内不含 LLM 调用与 agent 循环，快照为纯文本输入、ref 为纯文本输出
- 默认阻断私网地址，密码/验证码/卡号字段以 [redacted] 输出
- 支持 headless 运行于服务器、CI 或容器

## 适用场景

- 让自有 agent 以纯文本方式读取并操作网页
- 在 CI 或容器中以 headless 方式自动化浏览器任务
- 为编程 agent（Claude Code 等）安装技能以驱动浏览器

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L40: browserclaw is the browser tool, not the agent. Your model reads text, the thing it's best at, and hands back a ref
> L58:  No framework opinions, no agent loop, no hosted platform. An npm library that runs headless on a server, in CI, or
> L131: browserclaw never calls an LLM or decides anything; you do. Here is the whole loop wired to a real model. Install 

## 星数曲线

```mermaid
xychart-beta
    title "idan-rubin/browserclaw 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-18", "2026-12-30", "2026-12-31"]
    y-axis "stars" 81 --> 85
    line [83, 82, 83, 84, 84]
```

2026-12-02 83 → 2026-12-31 84（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6bf8cda68867` · [字段定义](../../DATASET.md)*
