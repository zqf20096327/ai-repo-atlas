# n-delic/decompdecomp

⭐ 295 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/n-delic/decompdecomp) · [官网](http://decomp.ndelic.com/) · 组织维护

**AI 助手辅助将自有游戏反编译为可逐字节复现的 C/C++ 的桌面应用**

面向自有游戏的反编译桌面应用（Linux/Windows/macOS），工作流为：导入 ROM/光盘镜像/程序文件，helper agent 编写 C/C++，用游戏原版编译器构建，仅当结果与原游戏逐字节一致时才判定函数匹配，最终导出可重新构建游戏的 decomp 工程。 autopilot 先免费匹配简单函数，Deep permuter 用本地重写且不消耗 AI token；agent 可选 API 模型或 CLI 工具，也可通过 MCP 接入其他 AI 工具。支持的主机平台覆盖 N64、PS1-PS5、GameCube/Wii、Xbox、DS、GBA 等，专有编译器需在 Setup 中接受其许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 函数匹配以逐字节一致为判定标准，导出可重建原游戏
- autopilot 免费匹配简单函数；Deep permuter 本地重写不耗 AI token
- 支持任意 API 模型或多种 CLI agent，可并行处理不同函数
- 通过 MCP 可接入其他 AI 工具，含连接 URL 与 token 管理

## 适用场景

- 把自己拥有的老游戏反编译为可读且可重建的 C/C++ 工程
- 多个 AI agent 并行攻坚游戏中的不同函数
- 在无桌面服务器上通过 SSH 隧道用浏览器操作 GUI

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: decompdecomp is an app that decompiles games you own. Helper agents write C or C++, the game's original compiler bu
> L94: 3. **Watch the map.** Each square is a function and turns green when it matches. The autopilot matches the easy fun
> L145: **Connect another AI tool with MCP.** In **Agents & models**, choose **Connect another AI tool with MCP**, select 

## 星数曲线

```mermaid
xychart-beta
    title "n-delic/decompdecomp 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 283 --> 296
    line [284, 285, 287, 288, 290, 291, 292, 290, 293, 295, 295]
```

2026-12-05 284 → 2026-12-21 295（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f0576f12f886` · [字段定义](../../DATASET.md)*
