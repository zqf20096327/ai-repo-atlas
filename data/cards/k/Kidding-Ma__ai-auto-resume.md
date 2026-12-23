# Kidding-Ma/ai-auto-resume

⭐ 24 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Kidding-Ma/ai-auto-resume) · 个人维护 · 中文 README

**把简历材料交给 AI 助手，本地生成 PDF 与 TeX 简历**

一套本地运行的简历生成工作流：将旧简历、笔记、代码或 JD 放入文件夹，由可读写本地文件并执行命令的 AI 编码助手（Codex、Claude Code 等）按 AGENTS.md 流程调用 scan/render/build 脚本，从材料中选取有据可查的经历，生成单页 A4 PDF 与可编辑 TeX 源码。build --check 用 XeLaTeX 双遍编译并逐页核查版式；脚本本地运行、不内置 AI API、不上传文件，未确认项记入 review.md。需 Python 3.10+ 与 XeLaTeX 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- scan/render/build 三步工作流：读取材料、成稿、XeLaTeX 编译并逐页复核
- 支持按 JD 派生定向稿与中英文多版本，复核记录随稿带入
- 脚本本地运行，不内置 AI API、不上传文件
- 样例数据可本地零依赖复跑验证

## 适用场景

- 从零散项目笔记快速整理出一页可投递的简历
- 针对某个岗位 JD 派生定制版本
- 生成中英文双版本简历并保持内容一致

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: 把旧简历、项目笔记和目标岗位放进一个文件夹。AI 从材料中挑选有据可查的经历，生成一页 A4 简历，交付可复制文字的 PDF 和可继续修改的 TeX 源码包。
> L21: Codex、OpenCode + DeepSeek、DeepSeek Harness、Claude Code、Antigravity 和 Cursor 等能读写本地文件并运行命令的助手都可以执行。使用下载或修改过的工具时，把上面的
> L43: 1. **读取原件。** `scan` 提取多编码 TXT、Markdown、Word 表格和 PDF 文本，标出附图与疑似扫描页。它按内容复用缓存，跳过密钥、链接和输出目录。

## 星数曲线

```mermaid
xychart-beta
    title "Kidding-Ma/ai-auto-resume 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-24 24 → 2026-12-23 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4bc4117f6e6f` · [字段定义](../../DATASET.md)*
