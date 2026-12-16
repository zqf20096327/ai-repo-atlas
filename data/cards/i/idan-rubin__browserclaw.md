# idan-rubin/browserclaw

⭐ 82 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/idan-rubin/browserclaw) · 个人维护

**为 AI agent 提供无选择器的浏览器自动化库**

基于 Playwright 的 TypeScript/Node 浏览器自动化库：调用 snapshot() 生成带编号 ref 的 AI 可读文本树，模型返回 ref ID 后由库通过 Playwright locator 定位并执行动作。库内不调用模型、不做决策，推理循环由调用方代码持有，LLM 与 agent 为独立分层。支持 connect() 接入已启动的 Chrome（CDP 重试）、per-run 隔离 profile、stealth 反检测补丁，以及 Cloudflare/CAPTCHA 拦截页检测。可通过 npm 安装，并提供 skill/插件供编码 agent 驱动；配套开源 driver browserclaw-agent 以 Docker/Node 运行。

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

- Snapshot + ref 定位：编号 ref 经 Playwright locator 解析到唯一元素，无 CSS/XPath/视觉模型
- 库内无 LLM 调用与决策，agent 循环由调用方持有
- 检测 Cloudflare/hCaptcha/reCAPTCHA/Turnstile 拦截页并可等待
- connect() 接入已运行 Chrome，支持隔离 profile 与 stealth 补丁

## 适用场景

- 在自己的 agent 循环中嵌入浏览器操作能力
- 让 Claude Code/Codex/Cursor 驱动浏览器执行网页任务
- 在服务器、CI 或容器中无头运行浏览器自动化
- 在 agent 中检测并响应反爬挑战页

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **The browser tool, not the agent. You bring the brain.**
> L15: browserclaw is just the eyes and hands. Call `snapshot()` and get an AI-readable text tree where every interactive 
> L50: browserclaw never calls an LLM or decides anything; you do. The whole integration is snapshot in, ref out, act — he

## 星数曲线

```mermaid
xychart-beta
    title "idan-rubin/browserclaw 星数(近 4 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-12-14", "2026-12-16"]
    y-axis "stars" 81 --> 84
    line [82, 83, 82, 82]
```

2026-11-17 82 → 2026-12-16 82（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `33ffb8e36dc9` · [字段定义](../../DATASET.md)*
