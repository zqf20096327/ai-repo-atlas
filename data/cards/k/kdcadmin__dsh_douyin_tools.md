# kdcadmin/dsh_douyin_tools

⭐ 52 · JavaScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/kdcadmin/dsh_douyin_tools) · 个人维护 · 中文 README

**DSH 插件：自动刷抖音、转写看片、读评论互动并发视频**

DSH 平台的抖音自动化插件：按谷时窗口刷推荐流，下载短片音轨后用 faster-whisper 转写（ffmpeg 转 16kHz PCM16，whisper worker 180 秒超时），读评论、挑片写日报；可选执行点赞、评论（可 @ 指定人）、转发、私信回复、续火花与投稿（默认存草稿）。提供 35 个 dy_* MCP 工具，依赖本机 Chrome、Python venv（mcp、playwright、faster-whisper）与 ffmpeg。所有写动作默认关闭，带额度闸门与发送回执核对；登录态仅存本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 个 dy_* MCP 工具覆盖刷流、转写、评论、私信、投稿
- faster-whisper 本地转写视频音轨，支持 tiny/base/small 模型选择
- 写动作默认关闭并带额度、闸门与回执核对机制
- 插件自带记忆与人设文件，不依赖外部记忆插件

## 适用场景

- 每天自动刷推荐流并生成观看日报
- 自动回复自己视频下的新评论和指定联系人私信
- 把本地渲染好的成片投稿到抖音草稿

## 场景标签

`浏览器自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L5: > DSH 插件。每天替使用者刷抖音：**刷推荐流 → 看片（转写）→ 读评论 → 挑片写日报**，
> L19: 1. **装 Python 依赖（MCP）** —— 插件自带 Python MCP，依赖在 `vendor/douyin-mcp/requirements.txt`（`mcp<2`、`playwright`、`faster-wh
> L28: 4. **配模型 / 出片目录** —— DSH 里把模型配成能用的（默认 `deepseek-account` / `deepseek-flash`）；`headlessModel` 留空=跟随默认模型。要发本地成片才填成片目录

## 星数曲线

```mermaid
xychart-beta
    title "kdcadmin/dsh_douyin_tools 星数(近 17 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-27", "2026-11-29", "2026-12-04"]
    y-axis "stars" 6 --> 56
    line [10, 12, 14, 15, 30, 34, 37, 39, 41, 45, 47, 48, 49, 52, 51, 52, 52]
```

2026-10-30 10 → 2026-12-04 52（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 low · 依据 README sha `2110097a8f12` · [字段定义](../../DATASET.md)*
