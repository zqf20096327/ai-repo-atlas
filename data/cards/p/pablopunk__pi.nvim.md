# pablopunk/pi.nvim

⭐ 291 · Lua · MIT · 推送 2026-12-18 · [GitHub](https://github.com/pablopunk/pi.nvim) · 个人维护

**在 Neovim 中调用 pi CLI 编码 agent 的极简插件**

将 pi（一个极简 CLI AI 编码 agent）集成到 Neovim 的 Lua 插件：把当前缓冲区、光标周边行、可视选区及可选的 LSP 诊断作为上下文发送给 pi，异步执行并保持编辑不阻塞，完成后自动重载被 pi 修改的缓冲区。配置仅提供 provider/model/thinking/tools/session 等透传参数，默认无快捷键。依赖全局安装的 pi 二进制与 Neovim 0.10+，本插件自身不含模型调用逻辑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发送 buffer/选区/诊断上下文，未保存缓冲内容优先于磁盘文件
- 异步运行不阻塞编辑，成功后自动重载被修改的缓冲区
- 支持 provider/model/thinking/tools/session 等参数透传配置
- 暴露 get_cmd()/run() API 与状态栏回调供程序化调用

## 适用场景

- 在 Neovim 内直接让 agent 读写和修改当前文件
- 让 agent 只看到未保存的最新缓冲内容而非磁盘旧版本
- 按需挑选工具子集（如禁用 bash）控制 agent 权限

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A Neovim plugin for interacting with pi - the minimal cli agent.
> L21: - pi installed globally: `curl -fsSL https://pi.dev/install.sh | sh`

## 星数曲线

```mermaid
xychart-beta
    title "pablopunk/pi.nvim 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-22"]
    y-axis "stars" 287 --> 292
    line [288, 289, 290, 291, 290, 291, 291]
```

2026-11-23 288 → 2026-12-22 291（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f87224bd9e20` · [字段定义](../../DATASET.md)*
