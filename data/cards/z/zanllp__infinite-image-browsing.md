# zanllp/infinite-image-browsing

⭐ 1,380 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/zanllp/infinite-image-browsing) · 个人维护 · 中文 README

**图像/视频管理与语义检索工具，支持多种 AI 绘图软件元数据**

Infinite Image Browsing 是一个图像/视频管理应用，以三种方式使用：作为 SD-webui 扩展安装、独立 Python 程序运行、或桌面应用。核心机制包括基于标签的图像搜索（prompt/model/Lora 信息转为标签）、缩略图缓存加速、文件树预览与批量文件操作。AI 相关功能为 Smart Organize：用 embedding 按语义聚类图像并自动生成文件夹名，需配置 OPENAI_BASE_URL/OPENAI_API_KEY。可读取 SD-webui、ComfyUI、Fooocus、NovelAI、StableSwarmUI、Invoke.AI 等工具生成的元数据，并可作为 AI Agent 技能使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 SD-webui/ComfyUI/Fooocus/NovelAI/StableSwarmUI 等工具的生成元数据
- Smart Organize：基于 embedding 语义聚类自动整理图像并生成文件夹名
- 基于内容的重复/近似重复图像检测（图像哈希增量计算）
- 可作为 SD-webui 扩展、独立程序、桌面应用或 AI Agent 技能使用

## 适用场景

- 管理 Stable Diffusion 等工具批量生成的大量图像并按标签检索
- 用语义聚类自动整理按 prompt 分类的图像文件夹
- 远程服务器上的图像浏览与批量下载
- 查找重复或近似重复的图像文件

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L51: - You can install it as an extension on SD-webui.
> L102: AI-powered automatic file organization
> L104: - **Semantic Clustering**: Automatically groups similar images based on prompt semantics using AI embeddings

## 星数曲线

```mermaid
xychart-beta
    title "zanllp/infinite-image-browsing 星数(近 15 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02"]
    y-axis "stars" 1362 --> 1381
    line [1366, 1367, 1368, 1363, 1369, 1372, 1373, 1374, 1377, 1376, 1377, 1378, 1379, 1380, 1380]
```

2026-10-30 1,366 → 2026-12-02 1,380（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `28bdf9388236` · [字段定义](../../DATASET.md)*
