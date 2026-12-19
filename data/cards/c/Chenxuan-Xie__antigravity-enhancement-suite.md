# Chenxuan-Xie/antigravity-enhancement-suite

⭐ 37 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Chenxuan-Xie/antigravity-enhancement-suite) · 个人维护 · 中文 README

**Google Antigravity 桌面端的模块化界面与效率增强套件**

面向 Windows 版 Google Antigravity 2.0 桌面客户端的开源增强套件，通过外置无损引导与本机回环服务加载增强层，不改写官方 app.asar。提供 19 个独立模块：Claude 风格双色皮肤、2,890+ 词条简体中文汉化、Gemini 娘桌宠动画、Token 用量统计、历史全文检索与 Brain 清理、上下文健康与 KV Cache 监控、智能通知、网络诊断、多账号热切与第三方 API 中转，支持 3 套预设安装与控制中心热启停。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 项独立模块按需勾选安装，关闭即清除 DOM、监听器与定时器
- 零改写官方 app.asar，官方自动更新后从快捷方式重启即可恢复
- Token 统计中心只读解析本地 SQLite/Protobuf 会话库并支持 CSV/JSON 导出
- Gemini 娘桌宠内置 18 款动画，可一键扩展至 106 款 720p 透明动画

## 适用场景

- 给 Antigravity 桌面客户端做全量中文界面汉化
- 统计与导出 Antigravity 会话的真实 Token 用量
- 在同一客户端管理多个 Google 账号并热切换
- 接入第三方 OpenAI/Anthropic 中转 API 并测速选路

## 场景标签

 · 领域:桌面工具/AI 客户端增强

## 证据(README 行号)

> L25: **Antigravity Enhancement Suite** 是专为 **Google Antigravity 2.0 桌面端（Windows，全面兼容 v2.22 – v2.33+）** 打造的一站式开源模块化增强套件：
> L27: - **真模块化、零捆绑**：19 项独立组件统一由元数据注册表驱动，安装时可按 3 套预设或逐项勾选；未勾选的组件**不复制源码、不安装插件、不打入渲染脚本**，对应接口按未安装返回 `501`；已装模块可在控制中心热启停，关闭
> L29: - **美学、陪伴与工程效率三位一体**：将 **Claude 羊皮纸/暖炭黑双色皮肤**、**2,890+ 全量汉化**、**Q 版异瞳猫娘「Gemini 娘」桌宠**，与 **总体 Token 统计中心**、**全局历史全文检

## 星数曲线

```mermaid
xychart-beta
    title "Chenxuan-Xie/antigravity-enhancement-suite 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 19 --> 38
    line [20, 21, 23, 29, 30, 32, 33, 34, 36, 37, 37]
```

2026-12-04 20 → 2026-12-19 37（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3107e9bd0927` · [字段定义](../../DATASET.md)*
