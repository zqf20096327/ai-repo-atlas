# iyuenan3/xiaohongshu-tool

⭐ 10 · TypeScript · MIT · 推送 2026-08-24 · [GitHub](https://github.com/iyuenan3/xiaohongshu-tool) · 个人维护 · 中文 README

**给小红书运营者的 AI 桌面自动化工具：发布/互动/采集**

基于 Electron + Chromium 的桌面小红书浏览器，内嵌 Go MCP 服务（go-rod CDP 自动化），AI 侧边栏通过 OpenAI 兼容 tool-calling 驱动发布、评论、点赞、收藏、搜索、数据采集与定时工作流。自主运营模式下给定账号画像，由 Planner 生成一周运营计划并执行，互动自动、发布需人工确认（发布闸门）。支持 BYOK 配置 OpenAI 兼容接口，保存前验证鉴权与工具调用能力。源码构建运行，MIT 许可。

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

- Go MCP 子进程 + CDP attach 模式，复用 Electron Chromium 共享登录态
- Planner 据账号画像生成一周运营计划并实例化为定时工作流
- feed 序号寻址防 LLM 抄错 ID，发布工具带快速失败超时
- BYOK：OpenAI 兼容 Base URL，保存前最小 tools 请求验证配置

## 适用场景

- 让 AI 按账号画像自动执行一周互动运营
- 定时发布内容并在待审队列人工确认后发出
- 批量采集小红书搜索/ feed 数据
- 通过对话完成点赞、评论、收藏等日常互动

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: 基于 **Electron + Chromium** 的桌面小红书浏览器，内嵌 **Go MCP 服务**提供自动化工具，AI 侧边栏通过 LLM 驱动操作小红书（发布 / 评论 / 点赞 / 收藏 / 搜索 / 数据采集 / 定时
> L27: - AI 对话走 OpenAI 兼容的 tool-calling：LLM 决定调用哪个工具 → agent 执行 → 结果回灌 → 直到完成
> L31: 给定账号画像（赛道 / 人设 / 频率 / 禁忌 / 素材），AI 自主规划并执行运营，分级自主度（互动全自动、发布人工确认）：

## 星数曲线

```mermaid
xychart-beta
    title "iyuenan3/xiaohongshu-tool 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c350bd8cd495` · [字段定义](../../DATASET.md)*
