# SiteQ8/LLM-DFIR

⭐ 14 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/SiteQ8/LLM-DFIR) · [官网](https://siteq8.github.io/LLM-DFIR/) · 个人维护

**给数字取证人员：收集 LLM 工具留在机器上的痕迹**

面向数字取证调查者的收集与阅卷工具，分两部分：一个跨 Windows/macOS/Linux 的单文件 Python 采集脚本，扫描 15 类 LLM 相关痕迹位置（MCP 配置、IDE 插件目录、API 客户端、向量库、本地 LLM 缓存等），输出时间线、SHA-256 清单、IOC 与 HTML 报告；以及一个纯浏览器端的 workbench 用于导入并阅读证据，支持多案件管理、16 条阅读指引与 3 个事件剧本。脚本无第三方库依赖，需 Python 3.9+；README 明确多处限制：不复制文件、跳过超大文件与超过 500 文件的目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 Python 脚本，无库依赖，覆盖 Windows/macOS/Linux
- 扫描 15 类 LLM 痕迹位置，检测 API 密钥、prompt injection 与敏感数据模式
- 浏览器端 workbench 全程本地运行，支持多案件与导出
- 提供 3 个事件响应剧本与 16 条痕迹阅读指引

## 适用场景

- 排查某台机器上使用过哪些 AI 工具及留下了什么
- 调查敏感数据或 API 密钥是否被发送给外部模型
- 取证前盘点 LLM 相关痕迹并生成可交付报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: It is made for the digital investigator and comes in two parts: a script to run on the machine, and a workbench in t
> L13: One Python file for Windows, macOS and Linux, with no library to install. It needs Python 3.9 or later.

## 星数曲线

```mermaid
xychart-beta
    title "SiteQ8/LLM-DFIR 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-24 14 → 2026-12-25 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8711a4ac48d9` · [字段定义](../../DATASET.md)*
