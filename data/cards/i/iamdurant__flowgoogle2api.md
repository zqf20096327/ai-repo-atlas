# iamdurant/flowgoogle2api

⭐ 14 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/iamdurant/flowgoogle2api) · 个人维护 · 中文 README

**把 Google Flow 图像生成封装成 OpenAI 兼容 API 的自建网关**

通过 Playwright 驱动 Chrome 在 flow.google.com 页面内调用内部接口，将 Google Flow（nano banana）的图像生成与编辑封装为 OpenAI 兼容 API（/v1/images/generations、/v1/images/edits、/v1/chat/completions）。核心机制包括多账号 Cookie 轮换与调度、每账号隔离 BrowserContext、新标签页串行预热以规避风控、2K 输出失败降级 1K、/admin 管理台支持账号热增删改与请求日志。属非官方逆向项目，上游接口可能变更，可能违反 Google 服务条款。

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

- OpenAI 兼容的图像生成/编辑/对话接口，支持 SSE 流式
- 多账号轮换与每账号隔离 BrowserContext，Cookie 自动轮换续期
- 预热斜坡机制规避账号级风控，2K 失败自动降级 1K
- /admin 管理台：账号热增删改、Cookie 导入校验、请求日志

## 适用场景

- 给本地或团队应用提供 OpenAI 格式的图像生成 API
- 用多个 Google 账号池化提高图像生成并发
- 通过管理台集中监控账号状态与请求日志

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: 把 Google Flow 的图像生成与编辑能力封装成 OpenAI 兼容 API。默认输出 2K，支持多账号轮换，自带账号管理台与请求日志。
> L9: - **OpenAI 兼容**：`/v1/models`、`/v1/images/generations`、`/v1/images/edits`、`/v1/chat/completions`

## 星数曲线

```mermaid
xychart-beta
    title "iamdurant/flowgoogle2api 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-14", "2026-12-30"]
    y-axis "stars" 9 --> 15
    line [10, 11, 13, 14, 14]
```

2026-12-01 10 → 2026-12-30 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4091e2b27a04` · [字段定义](../../DATASET.md)*
