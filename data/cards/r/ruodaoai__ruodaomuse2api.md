# ruodaoai/ruodaomuse2api

⭐ 4 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ruodaoai/ruodaomuse2api) · [官网](https://ruodao.com/open-source/ruodaomuse2api) · 组织维护 · 中文 README

**把 muse.ai 网页额度封装成 OpenAI 兼容本地 API 的工具**

由若道维护的上游 Muse2API 分支：通过浏览器自动化把 muse.ai 网页端的对话、文生图、文生视频额度反代为 OpenAI 兼容的本地 HTTP API（Chat Completions/Responses/图片/视频端点），支持 SSE 流式与异步任务轮询。内置多账号池轮转、Cookie 一键登录入池、账号 JSON 导入导出、管理台（用量/任务/媒体/接口测试）。提供 Windows 桌面版与源码运行两种方式，数据留在本机；README 提示需自行评估服务条款与账号风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点：对话、生图（b64_json/URL）、生视频（异步任务+轮询）
- 多账号池：轮询、会话续期、账号级代理、失败换号
- Windows 桌面版双击启动，独立 Chrome 一键登录抓取 Cookie
- 管理台覆盖总览、账号、任务记录、媒体库与用量

## 适用场景

- 把 muse.ai 额度接入任意 OpenAI 兼容客户端统一调用
- 多账号轮转提高可用额度管理
- 在 Windows 桌面本地部署对话/生图/生视频接口

## 场景标签

`图像生成` `视频生成` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: 把 muse.ai 网页端的对话、生图、生视频额度，封装成 **OpenAI 兼容的本地 API**：一个入口、一把密钥、一本用量账。账号池自动轮转，凭证、任务、媒体与调用记录全部留在本机。
> L15: |对话|`muse-spark`，OpenAI Chat Completions / Responses，支持 SSE 流式|

## 星数曲线

```mermaid
xychart-beta
    title "ruodaoai/ruodaomuse2api 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `80c9c54eb413` · [字段定义](../../DATASET.md)*
