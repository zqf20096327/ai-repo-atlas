# sjdhdbbf/dsh-doubao-gateway

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/sjdhdbbf/dsh-doubao-gateway) · 个人维护 · 中文 README

**把豆包模型接入 DeepSeek Harness 原生模型选择器的插件**

DSH（DeepSeek Harness）的本地插件：通过 ctx.llm.registerAdapter 把豆包注册为 DSH 原生供应商，接入对话菜单，无需填 Base URL 或 API Key。核心机制包括扫码/浏览器登录/JSON 导入的工作账号池（按可用性、额度调度并静默续期）、Playwright 维持的豆包网页会话（页面内签名与浏览器指纹）、图片/视频/音乐多模态创作中转、按模型/账号/Key 分组的用量统计与运行日志、自动签到。依赖 Node.js、Python 与 Chromium；上游接口变动可能导致登录或签名失效。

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

- 通过 LlmAdapter 将豆包注册为 DSH 原生供应商，共享工具调用/图片输入/流式输出/用量统计
- 多账号池调度（可用性、额度、亲和性）与凭证静默续期
- Playwright 网页会话：页面内生成 a_bogus/msToken/X-Bogus 签名，支持掉线检测与自动重登
- 文生图/参考图生图/文生视频/文生音乐与文件中转

## 适用场景

- 在 DeepSeek Harness 里不建 API Key 直接使用豆包分组模型
- 用多个工作账号按额度自动调度请求
- 在同一面板生成图片、视频、音乐并管理文件中转
- 查看按模型/账号/Key 分组的请求用量与运行日志

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: 把**豆包**接进 DeepSeek Harness（DSH）的原生模型选择器。登录后在对话底部直接选「豆包」分组，**不用填 Base URL、不用建 DSH 专用 API Key**。
> L5: 它和 DSH 里其它通用 HTTP 供应商的区别在于：模型是**注册进原生目录**的，和本地模型、官方模型出现在同一个菜单里，享受同一套工具调用、图片输入、流式输出与用量统计。
> L21: 通过 `ctx.llm.registerAdapter` 把豆包注册成 DSH 的原生供应商——与 Jet Hub 用的是同一个接口。

## 星数曲线

```mermaid
xychart-beta
    title "sjdhdbbf/dsh-doubao-gateway 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `1a3ce25ce55a` · [字段定义](../../DATASET.md)*
