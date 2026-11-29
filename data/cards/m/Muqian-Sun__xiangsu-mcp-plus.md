# Muqian-Sun/xiangsu-mcp-plus

⭐ 3 · JavaScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Muqian-Sun/xiangsu-mcp-plus) · 个人维护 · 中文 README

**给像塑（抖音 AR）用户的 MCP 服务：让 agent 操作编辑器与运营流程**

非官方的像塑（Douyin AR，macOS）MCP 扩展，由编辑器插件加 stdio MCP 服务两部分组成：原样转发像塑官方 MCP 工具并处理连接、超时与截图降级，另通过编辑器内部模块提供官方 MCP 之外的能力，包括官方素材库、添加对象菜单、AI 妆容/AI 3D/AR 视频任务、首页作品下载学习、特效提交送审、音源制作、运营数据读取等。依赖像塑版本（9.7.2 起实测），像塑升级后可能失效；仅限学习与个人制作。按客户端能力自动在扁平强类型与精简目录两种暴露模式间协商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 MCP 服务同时转发官方工具并扩展编辑器能力
- 支持素材库 AI 妆容、AI 3D（图生 3D、动作迁移、高斯点云）、AR 视频等任务提交与导入
- 首页作品下载打开，供 agent 读取场景、脚本和资源学习
- 对接运营平台只读接口，提供作品流水线、开工简报与赛道数据

## 适用场景

- 让 MCP 客户端（如 Claude Code）直接操作像塑编辑器制作特效
- 下载别人的首页作品供 agent 分析学习做法
- 在会话中完成图标设置、特效检测到提交审核的交付流程
- 读取运营数据跟踪作品审核状态、收益与选题方向

## 场景标签

 · 领域:AR 特效制作/MCP 工具链

## 证据(README 行号)

> L5: 像塑（Douyin AR，macOS）的 MCP 扩展：**一个 MCP 服务**同时提供像塑官方 MCP 的全部工具，以及官方 MCP 够不到的编辑器能力。
> L37: |编辑器插件 `XiangsuMcpPlus`|`editor-plugin/`|像塑用户插件。每个工程窗口里开一个只监听 `127.0.0.1`、带随机令牌的 RPC 服务，调用编辑器自身的模块|
> L38: |MCP 服务|`src/server.mjs`|stdio MCP。转发官方 MCP（`http://127.0.0.1:17320/mcp`），并把插件能力包装成工具|

## 星数曲线

```mermaid
xychart-beta
    title "Muqian-Sun/xiangsu-mcp-plus 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-11-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-28 3 → 2026-11-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `736635dce048` · [字段定义](../../DATASET.md)*
