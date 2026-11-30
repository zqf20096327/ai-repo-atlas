# idan-rubin/browserclaw

⭐ 83 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/idan-rubin/browserclaw) · 个人维护

**面向 agent 开发者的浏览器自动化库：快照加编号引用定位网页元素**

TypeScript/Node 库，源自 OpenClaw，基于 Playwright 构建，可嵌入任意 agent 循环。核心机制为 snapshot() 生成带编号引用的 AI 可读文本树，模型读文本返回引用 ID，库经 Playwright 定位器解析为唯一元素并执行动作。库内不做任何 LLM 调用、不含 agent 循环，推理由调用方代码持有。引用跨快照保持稳定，元素消失时抛出 StaleRefError 即刻失败。支持反检测启动选项、Cloudflare/CAPTCHA 拦截页检测、按运行隔离的 profile；npm 安装，需系统装有 Chromium 系浏览器。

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

- snapshot() 输出带编号 ref 的 AI 可读文本树，经 Playwright 定位器确定性解析元素
- 库内无 LLM 调用、无 agent 循环，文本快照替代截图以减少 token 消耗
- ref 跨快照稳定且不复用，元素消失时立即抛 StaleRefError（含 removed/expired 等原因）
- 检测 Cloudflare 与 hCaptcha/reCAPTCHA/Turnstile 拦截页，提供 stealth 反检测启动选项

## 适用场景

- 在自有的 agent 循环中调用浏览器操作原语，由你的代码决定每次动作
- 让 Claude Code/Codex/Cursor 等编码 agent 通过 skill 或插件驱动浏览器完成网页任务
- 在服务器、CI 或容器中无头运行浏览器自动化，配合挑战检测与隔离 profile

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: The AI-native browser automation library — born from OpenClaw, built on Playwright, embeddable in any TS/Node agent
> L41: browserclaw never calls an LLM or decides anything; you do. The whole integration is snapshot in, ref out, act — he
> L67: |browserclaw|JS/TS library; caller owns the loop|Snapshot refs → Playwright locators; no model calls inside the lib

## 星数曲线

```mermaid
xychart-beta
    title "idan-rubin/browserclaw 星数(近 3 点)"
    x-axis ["2026-10-28", "2026-11-20", "2026-11-30"]
    y-axis "stars" 81 --> 84
    line [82, 83, 83]
```

2026-10-28 82 → 2026-11-30 83（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ec30afa0bcdb` · [字段定义](../../DATASET.md)*
