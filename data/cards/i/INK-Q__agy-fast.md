# INK-Q/agy-fast

⭐ 6,343 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/INK-Q/agy-fast) · 个人维护

**给 Google Antigravity 编码代理提速省额度的本地 MCP 插件**

零依赖的本地 MCP 插件，运行于 Google Antigravity（CLI agy、Desktop 2.0、IDE），通过把高频搜索、多语言符号轮廓、原子多文件编辑、构建/测试检查合并为批量本地调用，并在会话开始时注入一次工作区快照，减少 LLM 回合数、计费额度与上传流量。安装路径写入 ~/.gemini/config/plugins/，更新默认仅通知需手动执行，也可独立作为纯 MCP stdio 服务器挂载到其他 MCP host。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 合并高频搜索/多文件编辑/构建测试为批量本地 MCP 调用
- SessionStart 钩子每次会话注入 ≤1.5 KB 工作区快照（约 35–50 ms）
- 8.8 KB UTF-8 内联硬上限，零磁盘溢出
- 可脱离 Antigravity 作为标准 MCP stdio 服务器被任意 host 挂载

## 适用场景

- 使用 Antigravity 编码代理时减少工具调用回合与等待时间
- 团队共享每仓库级插件配置以统一代理行为
- 在第三方 MCP host 中挂载批量搜索与批量编辑工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: **`agy-fast`** is a zero-dependency, policy-compliant local MCP plugin for **Google Antigravity** (CLI `agy`, Deskt
> L87: `agy-fast` is built Antigravity-first (full plugin with `SessionStart` hook, `rules/AGENTS.md`, and auto-updater). 
> L158: |**Local Stdio MCP Server**|`mcp_config.json` → `dist/mcp-server.mjs`|Persistent local process exposing 5 eagerly 

## 星数曲线

```mermaid
xychart-beta
    title "INK-Q/agy-fast 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1242 --> 6806
    line [1705, 1966, 2400, 2694, 2952, 3246, 3571, 3987, 4179, 4346, 4669, 5137, 5325, 5463, 5528, 5585, 5704, 5768, 5876, 5947, 5992, 6032, 6125, 6182, 6241, 6297, 6343]
```

2026-11-27 1,705 → 2026-12-26 6,343（+4,638）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `448d1476682e` · [字段定义](../../DATASET.md)*
