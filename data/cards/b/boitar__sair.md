# boitar/sair

⭐ 54 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/boitar/sair) · 个人维护 · 中文 README

**为国行 Apple 智能替换底层大模型的代理客户端重写插件**

SAIR 是面向 Surge、Loon、Stash、Shadowrocket、Quantumult X 与 Egern 六款代理客户端的模块/插件/覆写配置，利用 MITM 与双阶段脚本重写，将国行 Apple 智能（iOS 27.3+）发往阿里云通义千问网关的请求拦截并转换为 OpenAI `/v1/chat/completions` 格式，再把上游响应重组为 27 级 SSE 事件流喂回系统。覆盖写作工具、Siri 问答与视觉智能三个原生场景，保留原生 UI。需 iOS 27.3+ 设备、代理客户端开启 MITM、信任 CA 证书，以及一个 OpenAI 兼容上游 API Key；只处理 OpenAI 兼容接口，不转换非兼容协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拦截国行 Apple 智能请求并转为 OpenAI Chat Completions 格式，响应重组为 27 级 SSE 事件流
- 覆盖写作工具、Siri 问答、视觉智能三场景，保留原生交互动效
- 提供 6 个客户端的专用配置文件与 Web 在线安装中心，一键导入
- Safari Web 控制台可视化调参，支持官方千问回退保护与按场景超时

## 适用场景

- 在国行 iPhone 上让 Siri 与写作工具使用 OpenAI/Claude/Gemini/DeepSeek 等自选模型
- 用自建或聚合 API 替换 Apple 智能默认的通义千问通道
- 为视觉智能识图配置支持图片输入的自定义模型

## 场景标签

`模型网关` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L30: **SAIR** 本质上是一个面向主流代理客户端的**国行 Apple 智能请求重写与响应适配插件 / 模组**（而非网络层路由器）。
> L32: 国行版 **Apple 智能（Apple Intelligence）** 在调用第三方扩展能力时，会由系统通过标准 HTTPS 请求阿里云通义千问网关（`prod-yabuli.qianwen.com`）。SAIR 利用 **Su
> L33: 1. **请求拦截与协议转接**：捕获 Apple 智能发出的上下文、系统提示词与相机控制多模态图像，转换为标准的 OpenAI `/v1/chat/completions` 请求并转接至你指定的大模型 API；

## 星数曲线

```mermaid
xychart-beta
    title "boitar/sair 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1 --> 58
    line [5, 6, 10, 41, 48, 51, 52, 54, 54]
```

2026-11-24 5 → 2026-12-23 54（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `261285743b2b` · [字段定义](../../DATASET.md)*
