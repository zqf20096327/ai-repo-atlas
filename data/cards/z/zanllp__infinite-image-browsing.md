# zanllp/infinite-image-browsing

⭐ 1,389 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/zanllp/infinite-image-browsing) · 个人维护 · 中文 README

**AI 生成图像浏览管理工具：按语义组织与搜索图片**

面向 AI 生成图像与视频的本地/远程管理应用：按文件树浏览与批量文件操作、缩略图缓存加速、基于生成参数（prompt/model/Lora）的标签化精确与模糊搜索、全屏预览生成信息、重复图检测、按内容变体分组、生成趋势统计，以及基于嵌入的语义聚类自动整理（Smart Organize）。可读取 SD-webui、ComfyUI、Fooocus、NovelAI、StableSwarmUI、Invoke.AI 等工具的元数据。安装方式包括 SD-webui 扩展、独立 Python 程序和桌面安装包。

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

- 读取 SD-webui/ComfyUI/Fooocus/NovelAI/StableSwarmUI/Invoke.AI 的生成元数据
- 基于 prompt 语义的嵌入聚类自动整理，AI 生成文件夹名
- 按内容查找重复与近似重复图片（哈希对比，与文件名无关）
- 三种形态：SD-webui 扩展、独立 Python 程序、桌面安装包（Windows/macOS）

## 适用场景

- 浏览和管理 SD-webui/ComfyUI 等工具生成的大量图片
- 按 prompt 语义自动归类散乱的生成图目录
- 在生成图中查找重复或近似重复的图片
- 通过远程文件服务器预览和播放视频

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L114: ### 🗂️ Smart Organize
> L117: - **Semantic Clustering**: Automatically groups similar images based on prompt semantics using AI embeddings
> L51: - You can install it as an extension on SD-webui.
> L52: - You can run it independently using Python.
> L53: - The desktop app version is also available.

## 星数曲线

```mermaid
xychart-beta
    title "zanllp/infinite-image-browsing 星数(近 15 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1372 --> 1390
    line [1373, 1374, 1377, 1376, 1377, 1378, 1379, 1380, 1382, 1383, 1385, 1386, 1387, 1388, 1389]
```

2026-11-15 1,373 → 2026-12-14 1,389（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `0980139216e9` · [字段定义](../../DATASET.md)*
