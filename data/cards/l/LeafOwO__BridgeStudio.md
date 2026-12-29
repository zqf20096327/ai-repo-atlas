# LeafOwO/BridgeStudio

⭐ 6 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/LeafOwO/BridgeStudio) · 个人维护 · 中文 README

**给 ComfyUI 用户的本机素材管理与创作提交工作台**

本地优先的 ComfyUI 周边工作台：浏览器或 WebView2 桌面壳连接本机 127.0.0.1:8196 的轻量 Python 服务（基于标准库 http.server），27 个插件经 Plugin Bus 注册。功能覆盖图片参数解析入库、提示词/画风/LoRA 管理、工作流导入与字段映射、队列提交、图库归档与重抽。生成由外部 ComfyUI 执行，Studio 自身不打包模型与节点；提供 bin/agent.cmd 的 JSON/JSONL Agent 网关与中文离线手册。Windows 提供便携包，源码运行要求 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27 个插件经 Plugin Bus 注册 CLI、Web 路由、面板与存储
- 工作流导入支持 Subgraph 递归展平、rgthree Context 路由与视频字段推断
- bin/agent.cmd 提供 JSON/JSONL 标准流，能力白名单与非读取操作 confirm
- 统一图库支持多目录、SQLite 索引、回收站与一键重抽

## 适用场景

- 整理本地生成的图片素材并补录元数据、打标收藏
- 导入 ComfyUI 工作流并编辑字段映射后提交出图
- 统一管理提示词、画风档案与 LoRA 栈
- 从 Civitai 检索模型与提示词参数

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L15: > **一句话定位**：**Studio 负责组织和提交，ComfyUI 负责生成。**
> L21: 它不替代 ComfyUI，也不打包模型、节点或账号。把 **ComfyUI 当成生成引擎**，把 Studio 当成生成前后的控制台：
> L34: - 🤖 **为 AI 助手而设计**：`bin/agent.cmd` 提供 JSON/JSONL 标准流，能力目录可查询，读写分离，非读取操作强制 `confirm`，输出字段受投影限制。

## 星数曲线

```mermaid
xychart-beta
    title "LeafOwO/BridgeStudio 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-23", "2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-16 3 → 2026-12-29 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b3a3db02fbb3` · [字段定义](../../DATASET.md)*
