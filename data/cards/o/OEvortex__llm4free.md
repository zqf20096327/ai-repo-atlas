# OEvortex/llm4free

⭐ 397 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/OEvortex/llm4free) · [官网](https://pypi.org/project/llm4free/) · 个人维护

**接入 40+ 免费逆向后端的 Python 统一 LLM 工具包**

Python 包，将第三方 AI 网站的逆向工程后端统一适配到 OpenAI SDK 风格接口：22 个免登录与 13 个带 key 的聊天提供商、13 个文生图、11 个 TTS 与 2 个 STT、9 个搜索引擎。统一 Client 提供自动提供商选择、模型解析、实例缓存与故障转移，默认排除需认证的后端。附带 FastAPI 服务器（OpenAI/Anthropic 兼容路由）与 Rich CLI（搜索/天气/翻译等）。依赖 Python 3.10+，内置零依赖 HTTP 客户端；服务器默认关闭鉴权与限流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 Client：自动提供商选择、模型解析、实例缓存与故障转移
- OpenAI 兼容的 chat/images/audio 接口，支持流式与工具调用
- FastAPI 服务器暴露 OpenAI 与 Anthropic 兼容端点
- 内置标准库实现的 HTTP 客户端，可选浏览器 TLS 指纹伪装

## 适用场景

- 无 API key 情况下用 Python 调用多种免费 LLM/文生图/TTS 后端
- 本地起一个 OpenAI 兼容服务器统一访问多个逆向后端
- 通过一个接口做网页搜索、翻译、天气等查询

## 场景标签

`模型网关` `图像生成` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A collection of 35 chat, 13 image, and 11 text-to-speech providers plus 9 search engines — exposed through one Open
> L28: LLM4Free is a Python package that collects **reverse-engineered backends for third-party AI websites** and exposes 
> L36: - **Serving:** a FastAPI server exposing OpenAI- and Anthropic-compatible endpoints

## 星数曲线

```mermaid
xychart-beta
    title "OEvortex/llm4free 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 385 --> 398
    line [386, 387, 388, 389, 390, 391, 393, 396, 397, 397]
```

2026-12-04 386 → 2027-01-02 397（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `576ac749b5a0` · [字段定义](../../DATASET.md)*
