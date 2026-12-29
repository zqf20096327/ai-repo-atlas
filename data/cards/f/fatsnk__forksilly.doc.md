# fatsnk/forksilly.doc

⭐ 180 · Kotlin · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/fatsnk/forksilly.doc) · [官网](https://forksilly.qzz.io) · 个人维护 · 中文 README

**面向酒馆用户的安卓端 LLM 聊天与文生图客户端**

React Native/Expo 构建的安卓应用，兼容 SillyTavern（酒馆）V2 角色卡、世界书、正则、预设与聊天记录的导入导出；通过 API 模板引擎接入多种格式接口，内置工具调用与远程 MCP 服务，支持聊天中文生图（pollinations、openai 兼容格式、Stable Diffusion、NovelAI），可选接入嵌入模型做本地向量记忆。APK 于 releases 发布，自行打包需 Android 与 Java 环境。声明暂无 agent 功能，不支持 TTS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 SillyTavern V2 角色卡、世界书、正则、预设与聊天记录的双向导入导出
- API 模板引擎兼容任意格式 API，内置工具与远程 MCP 服务
- 聊天中文生图：pollinations / openai 兼容格式 / Stable Diffusion / NovelAI
- 可选接入嵌入模型，记忆保存到本地向量数据库

## 适用场景

- 在安卓手机上使用 SillyTavern 角色卡进行对话
- 聊天中直接触发 Stable Diffusion 文生图
- 为角色配置本地向量记忆与知识库

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L48: ForkSilly: *一个react native/expo项目，主要用于Android。适用于对sillytavern有一定使用经验的用户* ~~*小孩子不懂事，写着玩的🤕* *中文名*：*“傻叉”*（~~ 由于手机端sill
> L59: + 兼容sillytavern V2角色卡、世界书、正则、预设、聊天记录，可以随时导入导出。（兼容性指引）
> L68:  + 支持Stable Diffusion文生图功能(sd需开启监听：添加启动参数` --api --listen --cors-allow-origins '*'`)，请点击🔧图标进入更多选项-文生图，并添加API、预设并设置默

## 星数曲线

```mermaid
xychart-beta
    title "fatsnk/forksilly.doc 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 176 --> 181
    line [177, 179, 180, 179, 180, 178, 179, 180, 180]
```

2026-11-30 177 → 2026-12-29 180（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bdbd4365c8e9` · [字段定义](../../DATASET.md)*
