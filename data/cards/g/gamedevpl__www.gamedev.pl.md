# gamedevpl/www.gamedev.pl

⭐ 19 · TypeScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/gamedevpl/www.gamedev.pl) · [官网](https://www.gamedev.pl) · 组织维护

**MCP 接入的浏览器游戏众创平台：描述即由 agent 构建可玩游戏**

该仓库是 www.gamedev.pl 平台的开源实现：创作者用几句话描述想要的游戏，QA 门会先追问澄清问题形成规格，随后由托管构建器或用户自接的 MCP 编码 agent 编写真实代码；游戏经验证门与人工审核后进入目录并在浏览器运行，部分游戏支持手机作控制器围一块屏幕游玩。仓库含 Vite+React 前端、gamedevpl CLI 与远程 MCP 服务器；本地运行需 Node.js 20.19+，`npm run dev` 无需 API key。创建游戏处于 closed beta，调用需经审核的创作者账号；在线编码 agent 运行时为外部托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 描述→规格→QA 澄清问题→agent 编码→验证门的构建流水线
- MCP 与 gamedevpl CLI 双通道接入，支持 claude/codex/cursor 等多种客户端
- CI 强制从游戏源码派生触屏支持，保证目录内游戏可单指游玩
- 沙箱安全模型：iframe 无 allow-same-origin，无法访问父页面与凭据

## 适用场景

- 用自然语言描述并让 agent 为我构建一个可在浏览器玩的游戏
- 把我自己的 Cursor/Claude Code 等编码 agent 通过 MCP 接到平台上构建游戏
- 本地起一套街机目录与提交流程来开发平台本身
- 多人派对游戏中把手机当作控制器围屏游玩

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L14: You write a few sentences about a game you want. The app asks what it needs to know, then you
> L78: The tools cover one build round: opening or rejoining it, reading the brief and the engine
> L131:   web/               Vite + React + TypeScript — arcade, player, Creator Studio

## 星数曲线

```mermaid
xychart-beta
    title "gamedevpl/www.gamedev.pl 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-13", "2026-12-26"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-27 17 → 2026-12-26 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d10ffeaf7521` · [字段定义](../../DATASET.md)*
