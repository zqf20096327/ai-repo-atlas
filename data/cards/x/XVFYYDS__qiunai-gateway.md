# XVFYYDS/qiunai-gateway

⭐ 5 · Java · 推送 2026-12-19 · [GitHub](https://github.com/XVFYYDS/qiunai-gateway) · [官网](https://wg.dtpk.top) · 个人维护 · 中文 README

**Android 本地 AI API 聚合网关：统一接口、密钥隔离与请求脱敏**

基于 yetone/magpie 深度打造的 Android 原生 AI API 聚合网关客户端：在设备本地固定 Base URL，向 AI 客户端提供统一接口，真实上游密钥仅存于应用私有目录。支持 OpenAI/Anthropic/Gemini 及自定义兼容上游的多协议聚合、模型别名热切换与备用路由故障转移；内置请求级敏感信息脱敏与响应还原、原生插件市场与 OAuth 授权浏览器、用量/余额监控、局域网共享。提供 Releases APK 直接安装，也可自备 JDK 17 与 Android SDK 从源码构建（需自行放入约 348MB 的 Magpie/Bun 运行时二进制）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic/Gemini 多协议聚合，模型别名热切换与备用路由故障转移
- 请求级隐私脱敏（密钥/邮箱/手机号/自定义正则），响应返回自动还原
- 原生插件市场管理 Magpie 插件，内置 OAuth 专用授权浏览器
- 局域网共享使同 Wi-Fi 下的电脑/平板 Agent/IDE 工具接入本地网关

## 适用场景

- 在手机本地聚合多个上游 AI 供应商并统一下发接口
- 避免把真实上游 API Key 暴露给各类 AI 客户端
- 给发往上游的请求自动脱敏敏感信息
- 局域网内让桌面 IDE/Agent 工具复用手机上的网关配置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  面向 Android 的原生独立本地 AI API 聚合网关
> L15: - **固定 Base URL**：客户端只需配置一次 `http://127.0.0.1:3425/v1`（开启局域网共享后可使用局域网地址）与网关签发的 `Gateway Key`。
> L17: - **多协议聚合与容灾**：支持 `OpenAI` / `Anthropic` / `Gemini` 及自定义兼容上游，支持自动拉取模型列表、单供应商一键启停、模型别名热切换与备用路由故障转移。

## 星数曲线

```mermaid
xychart-beta
    title "XVFYYDS/qiunai-gateway 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-19", "2026-12-25"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-06 4 → 2026-12-25 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `49f3bd694017` · [字段定义](../../DATASET.md)*
