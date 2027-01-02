# nitzanpap/auto-tab-groups

⭐ 69 · TypeScript · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/nitzanpap/auto-tab-groups) · [官网](https://addons.mozilla.org/en-US/firefox/addon/auto-tab-groups/) · 个人维护

**按域名与自定义规则自动分组浏览器标签页的扩展**

跨浏览器（Chrome/Firefox，Manifest V3）扩展，在浏览时按根域名自动分组标签页，支持 ccSLD 国家域名处理、IP/localhost 特例、命名分组规则及 JSON 导入导出、颜色持久化、折叠/焦点模式与侧边栏。可选 AI 功能基于 WebLLM 在设备本地运行（WebGPU 加速，数据不出浏览器），可按主题建议分组、从自然语言描述生成规则，提供 6 个模型（360MB–3.8GB）可选。普通用户从商店安装；开发构建需 bun。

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

- 按根域名自动分组，含 ccSLD 与 IP/localhost 处理
- 自定义命名规则（优先级+回退）并支持 JSON 导入导出
- WebLLM 本地 AI：主题分组建议与自然语言规则生成，WebGPU 加速
- 单一代码库支持 Chrome 与 Firefox（WXT + TypeScript）

## 适用场景

- 把常用站点按域名自动整理成标签组
- 将通讯/开发/社交等一组域名归入命名分组
- 在不联网上传数据的前提下让 AI 按主题建议分组

## 场景标签

 · 领域:浏览器工具/效率

## 证据(README 行号)

> L30: - ✅ **Domain-based tab grouping** - Automatically groups tabs by website domain
> L37: - ✅ **AI-powered features** - On-device AI via WebLLM (privacy-first, no data leaves your browser)
> L92: All AI features run **entirely on your device** using WebLLM and WebGPU. No tab data ever leaves your browser.

## 星数曲线

```mermaid
xychart-beta
    title "nitzanpap/auto-tab-groups 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-18", "2026-12-19", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 63 --> 70
    line [64, 65, 66, 65, 66, 67, 68, 69, 69]
```

2026-12-04 64 → 2027-01-02 69（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `57bdcd73070c` · [字段定义](../../DATASET.md)*
