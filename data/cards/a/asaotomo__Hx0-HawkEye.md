# asaotomo/Hx0-HawkEye

⭐ 102 · 推送 2026-11-04 · [GitHub](https://github.com/asaotomo/Hx0-HawkEye) · [官网](https://www.hx0.store/products/hawkeye) · 个人维护 · 中文 README

**面向安全测试人员的浏览器抓包/改包/Fuzz 扩展，集成 AI 分析**

Chrome/Firefox 浏览器扩展形态的安全工作台，在真实标签页与登录态内提供抓包、拦截改包、WebSocket 帧重放、三点微型 Fuzz、147 项工具的编解码工作台、敏感信息与暗链检测，无需配置系统代理。AI 部分采用 BYOK：用户接入自有模型 API 后可用智能解码建议、Payload 生成、批量报文分析、页面助手与浏览器级 Agent；MCP Server（PRO）需另装 Node.js。功能分为社区版与专业版（PRO）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内闭环抓包/拦截/重放/微型 Fuzz，不改系统代理
- 147 项编解码工具，最多 16 步组合配方，含 SM 系列
- BYOK 接入多家模型 API，AI 解码建议在本地核验
- HawkEye MCP Server 暴露 54 项工具给外部 Agent Host

## 适用场景

- 授权测试中在浏览器内完成抓包、改包与重放排查
- 对响应批量做敏感信息与暗链初筛
- CTF 中多层编码的智能解码与还原
- 通过 MCP 让外部 Agent 调用浏览器与安全工具

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L55: **基础抓包无需配置系统代理。** Hx0 鹰眼是一款面向 Chrome、Firefox 和主流 Chromium 浏览器的轻量级安全工作台。它在用户真实标签页与登录态中统一提供**抓包与拦截改包（含 WebSocket）、流量重
> L64: #### 🤖 杀手锏：全流程 AI 智能赋能 (BYOK)
> L93: |**AI 分析（可选）**|单包分析基于实际捕获的请求/响应证据；批量分析在独立工作台逐条归纳并汇总。AI 任务台支持多阶段任务、Skills 与运行中补充线索。提供 OpenAI、DeepSeek、Grok、MiniMax、G

## 星数曲线

```mermaid
xychart-beta
    title "asaotomo/Hx0-HawkEye 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-12-03", "2026-12-05"]
    y-axis "stars" 98 --> 103
    line [100, 99, 101, 100, 101, 102, 102]
```

2026-11-02 100 → 2026-12-05 102（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `272e8cfcbb7f` · [字段定义](../../DATASET.md)*
