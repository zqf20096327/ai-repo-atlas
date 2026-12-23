# nitzanpap/auto-tab-groups

⭐ 66 · TypeScript · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/nitzanpap/auto-tab-groups) · [官网](https://addons.mozilla.org/en-US/firefox/addon/auto-tab-groups/) · 个人维护

**按域名与自定义规则自动分组浏览器标签页的扩展**

面向 Chrome 与 Firefox 用户的标签页管理扩展：基于 Manifest V3 的 Tab Groups API，按根域名实时自动分组，处理 ccSLD 二级域名、IP、localhost 等边界情况；支持命名规则组合多域名、规则 JSON 导入导出、颜色持久化、折叠/展开、Focus Mode 及侧边栏。另含可选的端侧 AI 功能：经 WebLLM/WebGPU 在本机分析标签页并建议主题分组、由自然语言描述生成规则，数据不出浏览器。开发基于 WXT + TypeScript，用 bun 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按域名/subdomain 实时自动分组，支持 ccSLD 多国域名处理
- 自定义命名规则、优先级回退与 JSON 导入导出
- 端侧 AI：WebLLM 建议主题分组、自然语言生成规则，数据不出浏览器
- 6 个可选模型（360MB–3.8GB），需 WebGPU 浏览器与 GPU

## 适用场景

- 把日常打开的标签按站点自动整理成组
- 用规则把多个相关站点归入同一命名分组
- 让本机 AI 根据打开的标签页给出主题式分组建议

## 场景标签

 · 领域:浏览器/效率工具

## 证据(README 行号)

> L5: A lightweight cross-browser extension that automatically groups open tabs by domain, with intelligent domain name ha
> L37: - ✅ **AI-powered features** - On-device AI via WebLLM (privacy-first, no data leaves your browser)
> L92: All AI features run **entirely on your device** using WebLLM and WebGPU. No tab data ever leaves your browser.

## 星数曲线

```mermaid
xychart-beta
    title "nitzanpap/auto-tab-groups 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 60 --> 67
    line [62, 61, 62, 63, 64, 65, 66, 65, 66, 66]
```

2026-11-24 62 → 2026-12-23 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0c82f14a2f87` · [字段定义](../../DATASET.md)*
