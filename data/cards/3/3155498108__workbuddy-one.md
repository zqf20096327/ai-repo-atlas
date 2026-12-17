# 3155498108/workbuddy-one

⭐ 16 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/3155498108/workbuddy-one) · 个人维护 · 中文 README

**给 WorkBuddy 桌面客户端加账号一键切换，并整合上游 API 面板**

在 workbuddy2api-panel 底座上开发的 Go/Windows 桌面工具，自身新增的功能是把 WorkBuddy 桌面客户端的登录态存为快照并一键覆盖切换，省去退出登录、扫码、重新初始化的流程；同时把上游的账号池、OpenAI 兼容 API 转发与 Web 管理面板装进同一进程和窗口。快照每 3 分钟自动同步续期，另提供对话 user_id 归并、自动更新与活动任务跟进。仅支持国内版客户端，需 Windows 10/11 与系统自带 Edge。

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

- 账号登录态整文件快照，切换时覆盖并重启客户端，不解密不伪造凭据
- 快照每 3 分钟同步活动登录态，随客户端 refresh token 续期
- 单进程复用同一 http.Server，账号切换页与上游 API 面板同窗口
- 自动更新支持多源并发探测、断点续传与失败回滚

## 适用场景

- 在 WorkBuddy 客户端里快速切换多个账号，不用反复扫码登录
- 把多个 CodeBuddy 账号跑成本地 OpenAI 兼容 API
- 跟踪账号登录态剩余有效期，避免快照过期失效

## 场景标签

 · 领域:开发者工具/API 接入管理

## 证据(README 行号)

> L9: > 我做的事情只有一件：**给 WorkBuddy 桌面客户端加了一个账号一键切换**，
> L41: `workbuddy2api-panel` 管的是"服务端账号池"——把多个 CodeBuddy 账号变成 OpenAI 兼容 API，

## 星数曲线

```mermaid
xychart-beta
    title "3155498108/workbuddy-one 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-17"]
    y-axis "stars" 10 --> 17
    line [11, 12, 13, 14, 16, 16]
```

2026-11-18 11 → 2026-12-17 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-19 · 置信度 high · 依据 README sha `90db8ba387ed` · [字段定义](../../DATASET.md)*
