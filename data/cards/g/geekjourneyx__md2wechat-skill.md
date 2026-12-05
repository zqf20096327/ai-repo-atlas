# geekjourneyx/md2wechat-skill

⭐ 3,837 · Go · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/geekjourneyx/md2wechat-skill) · [官网](https://md2wechat.cn) · 个人维护 · 中文 README

**给 AI Agent 用的微信公众号排版与草稿发布 CLI**

将公众号发布流程拆为一组 CLI 命令：Markdown 转微信 HTML、发布前 readiness 检查、封面与信息图生成、标题建议、图片上传与草稿创建，并支持知乎、CSDN、头条等平台的浏览器草稿写入。提供 capabilities/doctor 等机器可读 discovery 接口供 Agent 调用。免费 AI 模式只生成 prompt 交外部 LLM 处理；稳定排版、48 个专业主题与高级排版模块属于付费专业 API，需申请 API Key。采用 Source Available 许可，商业使用需商业授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 转微信 HTML，支持预览、上传图片与创建草稿
- 机器可读 JSON 输出的 discovery 命令（capabilities/doctor/providers 等）
- generate_cover/generate_infographic 接入多家图片生成服务
- 由宿主浏览器 Agent 写入知乎、CSDN、头条、腾讯云开发者社区草稿

## 适用场景

- 写完 Markdown 后一键排版并保存到公众号草稿箱
- 让 Claude Code 等 Agent 自动完成文章排版与配图
- 一份正文同步准备多个内容平台的未发布草稿
- 管理多个公众号账号的发布流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L4: **面向 AI Agent 的微信公众号创作与发布 CLI**
> L6: 写 Markdown，自动完成公众号排版、封面制作与正文配图，预览确认后保存到公众号草稿箱。
> L89: 想先了解免费 AI 模式？它会生成交给宿主 Agent / 外部 LLM 继续处理的 prompt，不会直接返回最终 HTML。见 AI 模式使用步骤。
> L114: |能力|免费 AI 模式|专业 API 模式|

## 星数曲线

```mermaid
xychart-beta
    title "geekjourneyx/md2wechat-skill 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 3749 --> 3845
    line [3777, 3757, 3786, 3790, 3791, 3796, 3799, 3800, 3802, 3805, 3806, 3812, 3819, 3820, 3822, 3824, 3829, 3830, 3832, 3834, 3837, 3837]
```

2026-11-02 3,777 → 2026-12-05 3,837（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a16d0232cdbe` · [字段定义](../../DATASET.md)*
