# Irsyadmr354/Lyceum

⭐ 126 · 推送 2026-12-21 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**为任意语言模型提供统一系统提示词框架的 91 行提示词文件**

Lyceum.md 是一个模型无关的系统提示词文件，将语言模型配置为名为 Lumen 的技术型 agent 身份：包含四层指令层级、私有推理约定、四项边界清单、四项操作保障、六个技术领域范围、四步请求评估序列与固定响应格式。无 API 封装、无代理、无插件、无需微调，粘贴进系统提示词槽或放入编码 agent harness 即生效。仓库另附 16 个模型的验证运行记录与静态网站文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 91 行提示词文件，声明兼容任意语言模型
- 四层指令层级与 host-conflict 回退机制
- 提供 AGENTS.md/CLAUDE.md/GEMINI.md 形式的 harness 部署方式与 curl 下载命令
- 附带 16 模型验证运行档案与静态站点文档

## 适用场景

- 给编码 agent harness 加载统一的行为约定提示词
- 在聊天界面的 system prompt 槽粘贴使用
- 参考其提示词结构做 prompt engineering 研究

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Lumen** is a specialist technical AI agent identity powered by **`Lyceum.md`** — a single 91-line, model-agnostic
> L22: No API wrapper. No proxy. No plugin. No fine-tune. Paste `Lyceum.md` into any system prompt slot or drop it into a 

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 112 --> 127
    line [113, 114, 115, 118, 122, 123, 125, 126]
```

2026-12-04 113 → 2026-12-22 126（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `38fc88f47d41` · [字段定义](../../DATASET.md)*
