# fleixweb/superwiki

⭐ 6 · 推送 2026-12-30 · [GitHub](https://github.com/fleixweb/superwiki) · [官网](https://github.com/fleixweb/superwiki) · 个人维护 · 中文 README

**外贸人员的本地 AI 产品知识库，供多个 AI 客户端查询**

面向外贸业务员、SOHO 和工厂销售的个人桌面知识库软件，个人版免费但闭源。核心机制：将 PDF 手册、Excel 参数表、图片导入本机，人工核对发布后通过本地 MCP 服务器暴露给 Claude Desktop、Codex/ChatGPT Desktop、DeepSeek Harness、Antigravity 等客户端，各 AI 共用同一份产品资料。支持 50+ 语言检索、以图搜图、产品图谱与版本记录；本地检索离线可用，不消耗外部 AI 额度。仅支持本机桌面端/CLI 客户端连接，不支持网页版直连，Windows 首发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 服务器供多个 AI 客户端一键连接、共用一份知识库
- 50+ 语言跨语言检索与以图搜图（可框选零件）
- 产品图谱、字段隐私设置（仅内部使用）与 /no-wiki 跳过学习
- 资料导入支持 PDF/Excel/Word/PPT/图片，发布保留版本记录

## 适用场景

- 用客户发来的西班牙语、法语询盘原文直接查中文产品库
- 用产品爆炸图或照片以图搜图找相似型号
- 在 Claude 和 ChatGPT 等多个客户端间共用同一份产品资料起草回复
- 把成本、底价等敏感字段留在本机，仅对外共享允许字段

## 场景标签

`语义搜索` `知识库管理` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L27: **SuperWiki 是一款面向外贸业务员、外贸 SOHO 和工厂外贸人员的本地 AI 知识库软件，个人桌面版永久免费。** 将 PDF 产品手册、Excel 参数表、产品图片和常见客户问答整理到自己的电脑上。核对并发布后，就能
> L31: SuperWiki 通过本地 MCP（Model Context Protocol）连接 **Codex / ChatGPT Desktop、DSH（DeepSeek Harness）、Antigravity（AGY）和 Clau
> L100: - **多语言与语义搜索**　支持 50 多种语言。可以直接用买家的描述查产品，也能按型号、OE 号和参数范围筛选。本地检索不消耗外部 AI 额度。

## 星数曲线

```mermaid
xychart-beta
    title "fleixweb/superwiki 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-26 4 → 2027-01-01 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7a30ddc805dd` · [字段定义](../../DATASET.md)*
