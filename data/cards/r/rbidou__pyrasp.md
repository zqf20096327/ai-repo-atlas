# rbidou/pyrasp

⭐ 40 · Python · NOASSERTION · 推送 2026-10-25 · [GitHub](https://github.com/rbidou/pyrasp) · [官网](https://pyrasp.paracyberbellum.io) · 个人维护

**给 Python Web/Serverless/MCP 服务提供运行时自我防护**

PyRASP 是面向 Python 生态的应用运行时自我防护（RASP）包，以库形式嵌入 Flask、FastAPI、aiohttp、Django 等 Web 服务、ASGI/WSGI 网关及 MCP 服务器，从应用内部抵御常见 Web 攻击；同时提供 CPU/内存、请求数等遥测，并实现零信任应用访问控制。AI 相关能力包括防护 MCP 服务器工具免遭恶意输入注入与 PII/凭据泄露，以及保护 LLM 前端免受提示注入。检测不依赖签名，采用诱饵、阈值、系统与应用内部信息及机器学习。配置支持本地文件或远程服务器，日志与遥测可外发；0.8.3 起不再支持 AWS Lambda。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌入 Flask/FastAPI/Django/aiohttp 及 ASGI/WSGI 网关的运行时防护
- 防护 MCP 服务器工具的恶意输入注入与 PII/凭据泄露
- 防护 LLM 前端的提示注入攻击
- 无签名检测：诱饵、阈值、系统内部信息与机器学习

## 适用场景

- 为 Flask/FastAPI/Django 应用加运行时攻击防护
- 为 MCP 服务器增加注入与数据泄露防护
- 为关键应用启用零信任浏览器访问控制

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: `PyRASP` is a **Runtime Application Self Protection** package for Python-based Web Servers (Flask, FastAPI, aiohht 
> L12: `PyRASP` provides full agentic AI security by protecting MCP servers tools from malicious inputs injections and dat
> L16: One specificity of `PyRASP` relies on the fact that it does not use signatures. Instead it will leverage decoys, th

## 星数曲线

```mermaid
xychart-beta
    title "rbidou/pyrasp 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-07 39 → 2026-12-07 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bd6fa69d2095` · [字段定义](../../DATASET.md)*
