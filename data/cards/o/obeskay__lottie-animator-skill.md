# obeskay/lottie-animator-skill

⭐ 29 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/obeskay/lottie-animator-skill) · [官网](https://obeskay.github.io/lottie-animator-skill/) · 个人维护

**给 AI agent 的 Lottie 动画技能与工具集：生成、检查、渲染动画**

以 agent skill 与 MCP server 两种形式提供 Lottie 动画工作流：22 个可按九种调色板重着色的示例配方、SVG 转 Lottie 转换器、针对渲染空白类缺陷的 linter、基于 lottie-web 的逐帧渲染器，以及 dotLottie 打包/解包与任意文件重着色工具。Python 工具无第三方依赖，渲染器需 Node 与本地 Chrome。既可在 Claude Code 中以插件安装，也可通过 MCP 在 Cursor 等客户端使用，工具亦可独立命令行运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个示例配方，按七个颜色角色编写，可在九种调色板间重着色
- linter 检查渲染空白类缺陷（如 easing 句柄错位、缺 ip/op）并给出编号与修复
- 渲染器在真实 lottie-web 中逐帧采样，输出 PNG 帧、contact sheet 与 onion skin
- 提供 stdio MCP server，任意 MCP 客户端可调用同一组工具

## 适用场景

- 让 agent 为结账流程生成带品牌色的成功/错误动画
- 把 SVG logo 转换为带入场动画的 Lottie
- 排查下载的 Lottie 文件为何渲染空白
- 为 iOS 应用打包 .lottie 并压缩体积

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: An agent skill and MCP server for Lottie. Twenty-two recipes that re-skin in nine
> L6: palettes, SVG to Lottie, `.lottie` packing, a linter for the defects that render blank,
> L30: agent can use the same tools over MCP.

## 星数曲线

```mermaid
xychart-beta
    title "obeskay/lottie-animator-skill 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-10", "2026-12-24", "2026-12-25"]
    y-axis "stars" 24 --> 30
    line [25, 26, 28, 29, 29]
```

2026-11-26 25 → 2026-12-25 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7e3e8bbf9b8c` · [字段定义](../../DATASET.md)*
