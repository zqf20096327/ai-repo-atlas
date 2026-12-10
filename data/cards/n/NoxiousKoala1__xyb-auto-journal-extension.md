# NoxiousKoala1/xyb-auto-journal-extension

⭐ 3 · JavaScript · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/NoxiousKoala1/xyb-auto-journal-extension) · 个人维护 · 中文 README

**校友邦实习日志/周志/月志自动提交的浏览器扩展**

基于 Manifest V3 与 Side Panel 的 Chrome/Edge 浏览器扩展，面向需要在校友邦网页端提交实习日志、周志、月志的用户。核心机制：自动捕获 traineeId 并适配网页表单，在 MAIN World 激活 wangEditor v5 写入正文，识别日期字段并操作日历弹窗，支持草稿、仅填入、正式提交三种模式与队列本地持久化。AI 部分为模板改写：用户导入范文模板后，通过自配的 OpenAI 兼容 API 批量生成多篇文案。数据与 API Key 仅存于本地浏览器存储。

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

- 适配校友邦日志/周志/月志表单，支持日历翻月选择关联周期
- 模板 AI 批量改写，接入任意 OpenAI 兼容 API（内置 DeepSeek/Kimi/硅基流动/OpenAI 预设）
- 拖拽或上传 .txt/.md/.json 批量导入多篇记录
- 支持仅填入、保存草稿、正式提交三种执行模式与自定义间隔

## 适用场景

- 批量导入几十天的实习记录并依次提交
- 用一篇范文模板经 AI 改写生成多篇不雷同的日志
- 在校友邦网页端自动填写日期、正文与阅读权限字段

## 场景标签

`AI 写作` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: 一个基于 **Manifest V3 + Side Panel（原生侧边栏）** 的轻量浏览器扩展，用于在校友邦网页端（`www.xybsyw.com`）辅助管理、AI 模板改写与批量依次提交实习 **日志 / 周志 / 月志**
> L23: - **模板 AI 批量改写**：粘贴或导入一篇自己的范文模板，接入任意 OpenAI 兼容大模型 API（内置 DeepSeek / Kimi / 硅基流动 / OpenAI 快捷预设），按岗位与要求批量改写多篇不雷同文案并加入
> L25: - **精准适配校友邦网页端表单**：

## 星数曲线

```mermaid
xychart-beta
    title "NoxiousKoala1/xyb-auto-journal-extension 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `25c8f6dcbe4e` · [字段定义](../../DATASET.md)*
