# YippeeXuXu/TokenPass

⭐ 3 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/YippeeXuXu/TokenPass) · 个人维护 · 中文 README

**自托管限时 AI 体验券平台：现场发码扫码即配助手**

自托管的限时 AI 体验券分发平台：工作人员在 /pos 手机亮码生成 1/2/4/8 小时体验券，领取人扫码无需注册，一键复制配置话术给支持自定义接口的 AI 助手；发码即计时、到期失效、每券限领一次。后端提供统一网关（Chat Completions/Responses/Messages 共用鉴权与限速）、Redis 滚动窗口限速、按用量平滑降速、Magpie 式多账号路由组与回退，及合作方双钱包、五档毛利率预设等经营功能。MIT 许可，不包含模型服务或转售授权。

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

- 现场手机亮码发放限时体验券，扫码一键复制配置给 AI 助手，无需注册与共享上游 API Key
- 统一网关：Chat Completions、Responses、Messages 共用鉴权、限速与账本
- Redis 60 秒滚动窗口限速、单券平滑降速、Magpie 式多厂商路由组与账号回退
- 合作方双钱包、五档毛利率预设与智能自动调控

## 适用场景

- 培训营、社团、黑客松现场给参与者发放限时 AI 体验券
- 咖啡馆、共享办公等线下空间把 AI 体验随日卡或会员赠送
- 企业内训与展会为访客/外包人员开临时账号替代方案

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: # TokenPass · 限时 AI 体验券分发平台
> L65: - **统一入口**　助手只拿到本站地址、授权模型和临时密钥。Chat Completions、Responses 和 Messages 共用鉴权、限速与账本，支持无状态文本及函数工具调用。


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `27c25790e540` · [字段定义](../../DATASET.md)*
