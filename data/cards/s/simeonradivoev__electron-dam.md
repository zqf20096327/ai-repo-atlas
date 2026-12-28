# simeonradivoev/electron-dam

⭐ 17 · TypeScript · 推送 2026-12-20 · [GitHub](https://github.com/simeonradivoev/electron-dam) · 个人维护

**游戏资源的数字资产管理器：语义检索、音频听感搜索与本地 AI 打标**

基于 Electron/React/TypeScript 的游戏资产管理桌面应用：以 bundle 为单位从 Humble Bundle、itch.io、Fab、Unity Asset Store 导入资源，支持多格式 3D 模型预览、音频可视化播放、标签管理、压缩包内资源检索与重复文件/包清理。AI 相关功能为可选：通过 Ollama 本地生成元数据与标签，或使用内置模型；CLAP 模型实现按声音内容搜索；内置本地 MCP 服务器（默认关闭、只读）让 Claude Code 等 agent 检索资产库。数据以可读文件存储，便于备份与工具迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 服务器提供 9 类工具供 AI agent 检索与管理集合
- 下载 CLAP 模型（约 410 MB）实现按声音内容搜索与相似音查找
- Ollama 可选的本地元数据生成，或使用内置模型无 AI 运行
- 内容级重复文件/包/近似音检测，移入回收站并写报告

## 适用场景

- 不进游戏引擎即可浏览、检索、导出囤积的素材包
- 按语义或声音内容快速找到想要的音效资产
- 扫描并清理重复下载的素材包和重复文件
- 让 AI agent 通过 MCP 帮忙整理和挑选资产集合

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L4: A bundle based digital asset manager built on top of electron using React and typescript.
> L33: * Local MCP server so AI agents can find assets
> L19: * Easy Metadata Fetching with Ollama support

## 星数曲线

```mermaid
xychart-beta
    title "simeonradivoev/electron-dam 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b65ce229976f` · [字段定义](../../DATASET.md)*
