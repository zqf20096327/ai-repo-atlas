# asaotomo/Hx0-HawkEye

⭐ 103 · 推送 2026-12-13 · [GitHub](https://github.com/asaotomo/Hx0-HawkEye) · [官网](https://www.hx0.store/products/hawkeye) · 个人维护 · 中文 README

**面向安全测试者的浏览器抓包改包工作台，集成 Fuzz、MCP 与 AI Agent**

Chrome/Firefox 扩展形式的安全工作台，在真实浏览器标签页与登录态中提供抓包（HTTP/WebSocket）、队列式拦截改包、重放、微型 Fuzz（24 类内置字典）、147 项编解码工具、敏感信息与暗链检测。通过 BYOK 接入用户自有模型 API 实现 AI 用例生成、Payload 生成与报文分析；MCP 与浏览器级 Agent 属专业版功能。基础抓包无需配置系统代理，可选 MCP 接入需另行安装 Node.js。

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

- 抓包、拦截改包、重放与微型 Fuzz 闭环，无需配置系统代理
- 147 项编解码工具与最多 16 步配方，含 SM 系列、多层智能解码
- BYOK 接入多模型：OpenAI、DeepSeek、Ollama、LM Studio 等及自定义端点
- 55 项工具的 MCP 服务与浏览器级 Agent（PRO）

## 适用场景

- 日常联调与接口排障时在浏览器内抓包、改包、重放
- 授权范围内对 Web 接口做敏感信息检测与初筛
- 让 Agent 按字典 ID 预览和执行 Fuzz 测试计划
- 多层编码（CTF 类）的解码还原与报文分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L102: **基础抓包无需配置系统代理。** Hx0 鹰眼是一款面向 Chrome、Firefox 和主流 Chromium 浏览器的轻量级安全工作台。它在用户真实标签页与登录态中统一提供**抓包与拦截改包（含 WebSocket）、流量
> L144: |**AI 分析（可选）**|单包分析基于实际捕获的请求/响应证据；批量分析在独立工作台逐条归纳并汇总。AI 任务台支持多阶段任务、Skills 与运行中补充线索。提供 OpenAI、DeepSeek、Grok、MiniMax、
> L146: |**浏览器级 Agent（PRO）**|在真实标签页中多轮调用浏览器与 HawkEye 工具，可通过聊天管理抓包、拦截、代理、脚本和设置；支持目标/计划、附件、视觉证据与任务进度恢复。跨会话摘要记忆默认关闭，需用户开启。|

## 星数曲线

```mermaid
xychart-beta
    title "asaotomo/Hx0-HawkEye 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-03", "2026-12-06", "2026-12-18"]
    y-axis "stars" 100 --> 104
    line [101, 102, 103, 103]
```

2026-11-19 101 → 2026-12-18 103（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `557fb5315486` · [字段定义](../../DATASET.md)*
