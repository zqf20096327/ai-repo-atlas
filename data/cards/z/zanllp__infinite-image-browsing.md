# zanllp/infinite-image-browsing

⭐ 1,401 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/zanllp/infinite-image-browsing) · 个人维护 · 中文 README

**给 AI 绘图用户管理图片/视频的浏览器与整理工具**

IIB 是一个图片/视频管理应用：读取 SD-webui、ComfyUI、Fooocus、NovelAI 等生成图中的元数据，支持按 prompt/模型/Lora 标签检索、收藏、全屏预览、重复图与变体图聚类、TikTok 式浏览、Walk 模式遍历大文件夹、趋势统计与批量打包下载。AI 功能集中在 Smart Organize：基于 prompt 语义 embedding 自动聚类并生成文件夹名，需配置 OPENAI_BASE_URL 与 API key。提供 SD-webui 扩展、Python 独立运行与桌面安装包三种方式。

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

- 读取 SD-webui/ComfyUI/Fooocus/NovelAI/StableSwarmUI/Invoke.AI 等生成图元数据
- Smart Organize：基于语义 embedding 自动聚类整理并生成文件夹名
- 重复图与变体图检测（像素级/近似级，增量后台任务）
- 三种使用形态：SD-webui 扩展、Python 独立运行、桌面应用

## 适用场景

- 集中浏览和检索本地 AI 生成的海量图片
- 按语义自动把生成图整理进分类文件夹
- 清理重复图片并对比生成参数变体
- 在文件夹树中管理图片并批量打包下载

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L50: ### 💻 Multiple Usage Methods
> L114: ### 🗂️ Smart Organize
> L117: - **Semantic Clustering**: Automatically groups similar images based on prompt semantics using AI embeddings

## 星数曲线

```mermaid
xychart-beta
    title "zanllp/infinite-image-browsing 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1378 --> 1404
    line [1380, 1382, 1383, 1385, 1386, 1387, 1388, 1389, 1390, 1392, 1394, 1395, 1396, 1397, 1399, 1402, 1401, 1401]
```

2026-12-02 1,380 → 2027-01-01 1,401（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `8be79224324d` · [字段定义](../../DATASET.md)*
