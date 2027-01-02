# geekjourneyx/md2wechat-skill

⭐ 3,889 · Go · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/geekjourneyx/md2wechat-skill) · [官网](https://md2wechat.cn) · 个人维护 · 中文 README

**给 AI Agent 用的公众号创作发布 CLI：排版配图草稿**

Go 编写的命令行工具，把公众号发布流程拆成可验证命令：Markdown 转微信 HTML、发布前 readiness 检查、封面与信息图生成、上传素材与创建草稿、知乎/CSDN/头条等跨平台草稿准备。提供 capabilities/doctor/themes 等 JSON discovery 接口供 Agent 机读调用。免费 AI 模式只生成 prompt 交宿主 LLM 处理；稳定转换、专业主题与高级排版模块属付费 API，商业使用需授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 转微信 HTML，`:::module` 语法描述结构化排版
- inspect --json 输出标题、图片、cover、draft readiness 检查
- generate_cover/generate_infographic 经图片 provider 生成配图，支持 MiniMax H3 等服务
- sync prepare 本地准备正文，由宿主浏览器 Agent 写入知乎、CSDN、头条草稿

## 适用场景

- 写完 Markdown 一键排版并保存到公众号草稿箱
- 让 Claude Code 等 Agent 按机读接口自动完成发布前检查
- 为知乎、CSDN、头条批量准备未发布草稿
- 用 AI 生成公众号封面图和信息图

## 场景标签

`AI 写作` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: **面向 AI Agent 的微信公众号创作与发布 CLI**
> L27: md2wechat 把公众号发布流程拆成一组可验证的 CLI 命令：
> L114: |能力|免费 AI 模式|专业 API 模式|

## 星数曲线

```mermaid
xychart-beta
    title "geekjourneyx/md2wechat-skill 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3829 --> 3892
    line [3834, 3837, 3845, 3846, 3845, 3846, 3847, 3846, 3847, 3849, 3852, 3856, 3862, 3864, 3865, 3866, 3869, 3873, 3885, 3887, 3887]
```

2026-12-03 3,834 → 2027-01-02 3,887（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e950b01ad824` · [字段定义](../../DATASET.md)*
