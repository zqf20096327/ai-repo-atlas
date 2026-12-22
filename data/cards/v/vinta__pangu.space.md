# vinta/pangu.space

⭐ 29 · HTML · 推送 2026-12-17 · [GitHub](https://github.com/vinta/pangu.space) · [官网](https://pangu.space) · 个人维护 · 中文 README

**中日韩与西文间自动加空格的网站及 HTTP API 服务**

pangu 系列的在线服务形态：粘贴文本或在左侧输入、右侧返回加空格结果并高亮改动，同时提供 api.pangu.space/text 的 GET/QUERY/POST 接口，底层使用 pangu-js。默认基于正则规则；正则无法区分减号与分隔符等歧义符号时，可加 feature=ai-spacing 参数让 LLM 对符号逐个判定，模型失败时回退正则间距。限制包括歧义点最多 20 个、每日 AI 配额在 UTC 00:00 重置。本地开发用 npm workspaces 同时运行网站与 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供网页界面与 api.pangu.space HTTP API 两种使用方式
- feature=ai-spacing 参数让 LLM 判定歧义符号，失败时回退正则间距
- 错误响应带 code 字段，覆盖 8 种错误类型
- npm workspaces 结构支持同时本地运行网站与 API

## 适用场景

- 给中文文章里的英文单词与数字自动补空格排版
- 程序化调用 API 批量处理中英混排文本
- 处理正则规则无法判断的减号等歧义符号间距

## 场景标签

 · 领域:文本处理工具

## 证据(README 行号)

> L3: Opinionated paranoid text spacing: automatically inserts whitespace between CJK (Chinese, Japanese, Korean) and ANS 
> L48: Regex rules can't tell a minus sign from a separator, so add `feature=ai-spacing` to the query string and an LLM de
> L13: Try it at pangu.space: paste text on the left, get the spaced text on the right, with every added or removed space 

## 星数曲线

```mermaid
xychart-beta
    title "vinta/pangu.space 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-18", "2026-12-22"]
    y-axis "stars" 28 --> 32
    line [31, 29, 29]
```

2026-11-23 31 → 2026-12-22 29（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7d8c5cd64458` · [字段定义](../../DATASET.md)*
