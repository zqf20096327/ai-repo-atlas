# broxhq/qpilot

⭐ 14 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/broxhq/qpilot) · [官网](https://brox.sh/) · 组织维护

**为手工测试用例编写者提供 AI agent 在真实 Chrome 中执行 E2E 测试**

用户粘贴纯文本手工测试用例后，AI agent 在本地 Chrome 中逐步执行并输出每步 pass/fail/warn 判定，附期望/实际结果与截图。机制上通过 accessibility tree 读取页面、对每个通过步骤做独立二次核验、以像素和 RGB 度量尺寸颜色而非目测，支持请求 mock 与请求日志、OTP/captcha 暂停交人工。限制：模型须支持 tool calling，WebSocket 消息不记录，运行记录仅保存在内存中（最近 50 次）。提供 npm 命令行与 macOS/Windows 桌面应用两种形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 pass 步骤经独立模型调用二次核验，可疑结果降级为 warn
- 尺寸、位置、重叠与颜色从浏览器像素级测量而非模型目测
- 请求 mock、请求日志与控制台错误归因到具体步骤
- OTP/captcha 暂停询问用户，登录态可跨运行保留

## 适用场景

- 把 Confluence 里的手工测试用例直接在浏览器中执行并出报告
- 改版后无需维护测试脚本即可重跑回归用例
- 验证页面发出的 API 请求体与响应内容
- 批量运行文件夹中的 .md 测试用例

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Paste a manual test case. An AI agent runs it in real Chrome and tells you which step broke — with proof.
> L21: **Needs:** Node.js 20.12+, Google Chrome, and an Anthropic API key
> L74: 1. Paste a plain-text test case — the messy kind a PM writes in Confluence is fine.

## 星数曲线

```mermaid
xychart-beta
    title "broxhq/qpilot 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `10853ea2fd55` · [字段定义](../../DATASET.md)*
