# QIUZHI27/AI-Short-Drama-Studio

⭐ 12 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/QIUZHI27/AI-Short-Drama-Studio) · 个人维护 · 中文 README

**面向 AI Agent 的短剧/短视频创作技能包**

以 Agent Skills 形式发布的短剧与短视频创作工具包：把小说改成分集剧本、将一场戏拆成逐镜提示词、出片后做整片审核与逐段核对，并按七步进度跟踪制作状态。安装方式为下载 zip 解压后放入宿主技能目录（如 ~/.agents/skills/），在支持 Agent Skills 的工具中由 Agent 调用；本地可用 Python 3.12 的 status/check 命令核验示例项目，无需模型或 API 密钥。视频复刻需额外安装配套技能。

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

- 小说改编分集剧本与逐镜提示词生成
- 七步进度跟踪，支持指定某集某场改稿并查看受影响镜头
- 成片审核：检查接缝、逐段核对动作和表情
- 本地 status/check 命令核验项目，无需模型或 API 密钥

## 适用场景

- 把小说改编成多集短剧并生成分镜
- 制作 60 秒以内的短视频脚本
- 按参考图复刻原片运镜与人物

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  让 Agent 把小说改成分集剧本，把一场戏拆成逐镜提示词。也可以只改一句台词。
> L31: 2. 解压后，将整个 `ai-short-drama-studio` 文件夹放进宿主的技能目录，例如 `~/.agents/skills/`。

## 星数曲线

```mermaid
xychart-beta
    title "QIUZHI27/AI-Short-Drama-Studio 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-22", "2026-12-27", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-16 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `0cc6c285c92b` · [字段定义](../../DATASET.md)*
