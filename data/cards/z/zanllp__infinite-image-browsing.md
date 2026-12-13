# zanllp/infinite-image-browsing

⭐ 1,388 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/zanllp/infinite-image-browsing) · 个人维护 · 中文 README

**AI 绘图产物图片/视频管理器：浏览、检索与语义整理**

面向 AI 生成图像工作流的图片与视频管理应用：以缩略图网格、文件树、TikTok 式竖滑等方式浏览，读取 Stable Diffusion web UI、ComfyUI、Fooocus、NovelAI 等工具写入的生成元数据并转为可检索标签，支持去重图发现、基于 prompt 的变体分组与统计视图。AI 功能集中在 Smart Organize：用嵌入做语义聚类并自动生成文件夹名。三种使用形态：SD-webui 扩展、Python 独立运行、桌面安装包。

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
- Smart Organize：基于嵌入的语义聚类与 AI 生成的文件夹命名
- 按内容查找重复与近似重复图片，增量后台任务
- 三种形态：SD-webui 扩展、Python 独立运行、Windows/macOS 桌面包

## 适用场景

- 管理 SD-webui、ComfyUI 等产出的海量图片并按标签检索
- 整理生成图文件夹：按语义聚类自动归档并预览再执行
- 查找重复/近似重复图和同一 prompt 的参数变体
- 在远程服务器上浏览与传输图片/视频文件

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L50: ### 💻 Multiple Usage Methods
> L114: ### 🗂️ Smart Organize
> L117: - **Semantic Clustering**: Automatically groups similar images based on prompt semantics using AI embeddings

## 星数曲线

```mermaid
xychart-beta
    title "zanllp/infinite-image-browsing 星数(近 15 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 1371 --> 1389
    line [1372, 1373, 1374, 1377, 1376, 1377, 1378, 1379, 1380, 1382, 1383, 1385, 1386, 1387, 1388]
```

2026-11-14 1,372 → 2026-12-13 1,388（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `800722a2810f` · [字段定义](../../DATASET.md)*
