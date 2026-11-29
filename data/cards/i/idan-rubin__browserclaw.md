# idan-rubin/browserclaw

⭐ 83 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/idan-rubin/browserclaw) · 个人维护

**面向 AI agent 的浏览器自动化库：快照+ref 定位元素**

源自 OpenClaw 的 TypeScript/Node 库，内嵌到用户自有的 agent 循环中：调用 snapshot() 生成带编号 ref 的可读文本树，模型返回 ref ID 后由库经 Playwright locator 解析并执行点击、填写等操作，定位为确定性映射，库内不调用 LLM、不做决策。支持启动独立浏览器或 connect() 到远程调试浏览器，提供反检测、反爬挑战检测、隔离 profile 等能力。需系统已装 Chromium 系浏览器，可运行于服务器、CI 或容器。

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

- snapshot() 生成带编号 ref 的 AI 可读文本树，ref 经 Playwright locator 确定性解析
- 库内不调用 LLM、不决策，agent 循环由调用方持有
- 反检测启动参数与 stealth 注入；Cloudflare/CAPTCHA 挑战检测与等待
- 隔离 profile、私有网络地址默认阻断、StaleRefError 即时失败

## 适用场景

- 让自有 agent 循环驱动浏览器完成网页操作
- 在 CI 或容器中以 headless 方式跑浏览器自动化
- 检测页面是否处于 Cloudflare/CAPTCHA 挑战页并作出反应
- 在编码 agent（Claude Code 等）中以技能/插件形式控制浏览器

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: The AI-native browser automation library — born from OpenClaw, built on Playwright, embeddable in any TS/Node agent
> L41: browserclaw never calls an LLM or decides anything; you do. The whole integration is snapshot in, ref out, act — he
> L50: Swap Anthropic for any model — the snapshot is plain text in, a ref is plain text out. **Layered, not bundled:** th

## 星数曲线

```mermaid
xychart-beta
    title "idan-rubin/browserclaw 星数(近 3 点)"
    x-axis ["2026-10-27", "2026-11-20", "2026-11-29"]
    y-axis "stars" 81 --> 84
    line [82, 83, 83]
```

2026-10-27 82 → 2026-11-29 83（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c131a7781f52` · [字段定义](../../DATASET.md)*
