# cupskeee/NgenSprite

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/cupskeee/NgenSprite) · 个人维护

**本地运行的像素画生成与编辑工作室**

本地优先的开源像素画工具：在自有硬件上生成、清理、编辑并导出游戏可用素材，无需账号与云端推理。内置多种可互换引擎（程序化生成、LiliPixel 190M、SD 1.5、SDXL、FLUX.2 klein），在本机基准测试后路由到已验证配置；输出经像素管线与校验器处理，保证尺寸精确、调色板有界。附带像素编辑器（图层、动画帧、调色板替换）、CLI、API 与 MCP 服务器，支持本地引擎、免安装浏览器模式与 Docker 自托管三种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 硬件自适应：在本机基准测试每个引擎后路由到 Verified 配置
- 五种可互换引擎共享一个 API 与同一模型队列
- 内置 MCP 服务器，供 Claude、Cursor 等 MCP 客户端调用生成工具
- 输出经像素管线与校验器，模型下载固定上游 commit 并校验 SHA-256

## 适用场景

- 为游戏生成 32x32 等精确尺寸的像素精灵与 tileset
- 在浏览器中免安装试用程序化像素生成与编辑
- 通过 MCP 让 AI Agent 批量生成和处理像素素材
- Docker 自托管部署供团队使用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10:  Generate, clean up, edit and export game-ready pixel art on your own hardware.
> L35: - 🔌 **Interchangeable engines.** Procedural generators, LiliPixel 190M, SD 1.5, SDXL and FLUX.2 klein,
> L39: - 🤖 **Built for agents.** A built-in MCP server lets Claude, Cursor or any MCP client generate and

## 星数曲线

```mermaid
xychart-beta
    title "cupskeee/NgenSprite 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bb6ed36e8976` · [字段定义](../../DATASET.md)*
