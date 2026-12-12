# hypersniper05/MCP-Private-Browser

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/hypersniper05/MCP-Private-Browser) · 个人维护

**给 LLM 用的 Docker 隔离浏览器：经 MCP 驱动，内置 Tor 与人工接管**

将 Chromium 运行在一次性 Docker 容器中的 MCP 浏览器服务器：模型经 MCP（Streamable HTTP）驱动浏览器，用户可通过桌面或手机上的实时观看器旁观并随时接管点击、登录、标注页面元素。内置 Tor 出口按会话切换、30 分钟闲置自动回收容器、66 个工具覆盖 JS 注入、抓取、验证码辅助（OCR、逐帧跟踪）、可复用 recipe 记忆、保存登录会话与文件下载上传。需 Docker with Compose，开发需 npm 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型经 MCP 驱动容器内 Chromium，每会话独立容器与 Cookie
- Tor 与直连按会话切换，闲置 30 分钟自动移除容器
- 实时观看器支持人工接管、页面标注与音频
- 验证码/画布/滑块工具与成功步骤的 recipe 复用机制

## 适用场景

- 让模型代为浏览网页并实时旁观、必要时接管登录
- 通过 Tor 会话做注重隐私的网页抓取
- 配合 Claude Code 等 MCP 客户端做多会话并行浏览
- 自托管 SearXNG 搭建私有搜索链路

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: A private browser that you and your LLM share. The browser runs in a Docker container, not on your host machine, and
> L51: The MCP endpoint (Streamable HTTP) is `http://127.0.0.1:8940/mcp`.
> L67: Any harness or app that speaks MCP over Streamable HTTP, for example Claude Code, DeepSeek Harness, pi and llama.cp

## 星数曲线

```mermaid
xychart-beta
    title "hypersniper05/MCP-Private-Browser 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `66cb63c5a6df` · [字段定义](../../DATASET.md)*
