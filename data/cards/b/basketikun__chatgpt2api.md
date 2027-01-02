# basketikun/chatgpt2api

⭐ 7,255 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/basketikun/chatgpt2api) · [官网](https://linux.do) · 个人维护 · 中文 README

**为开发者提供 ChatGPT 官网能力的 OpenAI 兼容 API 代理**

用 Go 编写的 ChatGPT 官网接口逆向封装项目，把官网的图片生成、图片编辑、语音合成与转写、网页搜索等能力封装为 OpenAI 兼容的 HTTP 接口（/v1/images/generations、/v1/audio/speech 等）。内置 Web 创作台与号池管理：轮询账号执行任务、自动剔除失效 Token、支持 CPA/sub2api/access_token 四种账号导入，可配置 HTTP/SOCKS5 代理与 WARP/FlareSolverr。通过 Docker Compose 部署，空闲内存约 25MB；仅限个人学习与技术交流，存在账号封禁风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 兼容的图片生成/编辑、语音合成/转写、Chat Completions 与 Responses 接口
- 号池管理：账号轮询、Token 失效自动剔除、限流账号定时刷新、四种导入方式
- 支持网页端配置全局 HTTP/HTTPS/SOCKS5 代理及 WARP/FlareSolverr 运行时
- 内置创作台，支持生图、图片编辑、对话（联网搜索）与后台任务

## 适用场景

- 在 Cherry Studio、New API 等客户端中通过统一 OpenAI 接口调用图片生成与编辑
- 批量导入账号做号池轮询，供生图服务调用
- 本地 Docker 自托管一套带 Web 面板的画图与语音接口服务

## 场景标签

`语音合成` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3:  ChatGPT2API 主要是对 ChatGPT 官网相关能力进行逆向整理与封装，提供面向 ChatGPT 图片生成、图片编辑、多图组图编辑场景的 OpenAI 兼容图片 API / 代理，并集成在线画图、号池管理、多种账号导入方
> L65: - 兼容 `POST /v1/images/generations` 图片生成接口
> L94: - 支持四种导入方式：本地 CPA JSON 文件导入、远程 CPA 服务器导入、`sub2api` 服务器导入、`access_token` 导入

## 星数曲线

```mermaid
xychart-beta
    title "basketikun/chatgpt2api 星数(近 13 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7147 --> 7264
    line [7156, 7168, 7178, 7187, 7201, 7210, 7218, 7226, 7230, 7247, 7251, 7255, 7255]
```

2026-12-20 7,156 → 2027-01-02 7,255（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c147f5b21f52` · [字段定义](../../DATASET.md)*
