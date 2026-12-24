# iswalle/getnote-dsh-plugin

⭐ 10 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/iswalle/getnote-dsh-plugin) · 组织维护 · 中文 README

**把得到大脑笔记服务接入 DeepSeek Harness 的插件**

面向得到大脑（GetNote）用户的 DeepSeek Harness 插件：安装后通过自然语言在 DSH Agent 对话中搜索、保存、阅读和整理得到大脑笔记。插件直接调用得到大脑 OpenAPI，无需 GetNote CLI、MCP 配置或手填 API Key；授权走浏览器链接+确认码流程，凭据以 0600 权限存本地文件。支持语义搜索、按类型/时间/知识库筛选、长文分段阅读、保存与改写、删除等高风险操作前确认，暂不支持上传本地图片与新建知识库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- dsh plugin add 一条命令安装，浏览器授权无需手填 API Key
- 语义搜索、筛选列表、长笔记目录分段阅读与批量阅读
- 保存/修改/加删标签，删除与公开分享前请求用户确认
- OpenAPI 凭据本地保存（0600），不随工具返回发给模型

## 适用场景

- 在 DSH 对话里搜索和整理得到大脑笔记
- 把网页文章一键存入知识库并打标签
- 按时间/来源查找录音笔记并分段阅读长文

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: # 在 DeepSeek Harness 中使用得到大脑
> L3: 把得到大脑接入 DeepSeek Harness（`dsh`）。安装后，直接用自然语言搜索、保存、
> L4: 阅读和整理笔记。插件直接调用得到大脑 OpenAPI，不需要安装 GetNote CLI，也不需要

## 星数曲线

```mermaid
xychart-beta
    title "iswalle/getnote-dsh-plugin 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c1865079da47` · [字段定义](../../DATASET.md)*
