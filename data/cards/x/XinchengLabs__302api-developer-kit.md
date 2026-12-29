# XinchengLabs/302api-developer-kit

⭐ 111 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/XinchengLabs/302api-developer-kit) · [官网](https://302api.com) · 组织维护 · 中文 README

**一个 Key 接入 Claude/GPT/Gemini 的开发者资料与示例集**

302API 的开发者资料包：提供 Python/Node.js/cURL 可运行示例（对话、流式、工具调用、看图、文生图、prompt 缓存）、Claude Code/Codex CLI/Cline/Cherry Studio 等客户端配置、doctor.py 网络-鉴权-对话自检脚本、本地 Token 统计与纯标准库实现的离线账单验算器（含 69 项单元测试），以及无框架依赖的前端组件。仓库本身不提供服务端实现，示例调用按所用模型计费；示例关闭 SDK 自动重试，生产项目需自行设计超时重试与对账。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- doctor.py 零依赖自检：网络、鉴权、首条对话逐步定位
- 离线账单验算器覆盖缓存读写、长上下文倍率、分时价格，附 69 项单元测试
- Python/Node.js/cURL 三种语言的可运行示例，覆盖工具调用与 prompt 缓存
- 5 款客户端的现成配置与无框架前端组件

## 适用场景

- 接入前检测 API 连通性并完成首次调用
- 离线验算 API 账单与本地统计 Token 用量
- 为 Claude Code、Cline 等客户端配置 302API 接入
- 复制前端组件到自有站点展示模型筛选与服务状态

## 场景标签

`编码 Agent` `图像生成` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L8: **用一个 API Key 接入 Claude、GPT 和 Gemini。** 这里有可运行的 Python、Node.js 和 cURL 示例，Claude Code 与 Codex CLI 配置，以及接入前后的自检和用量工具。
> L144: - 本仓库公开的是接入资料、示例、客户端配置、前端组件和客户端侧的价格公式；**不包含**生产后端、账户与支付系统、服务端计费结算实现、生产配置或任何用户数据。

## 星数曲线

```mermaid
xychart-beta
    title "XinchengLabs/302api-developer-kit 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 110 --> 112
    line [111, 111]
```

2026-11-30 111 → 2026-12-29 111（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a4cd42155e17` · [字段定义](../../DATASET.md)*
