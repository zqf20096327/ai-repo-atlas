# acer1204/ComfyUI-CivitAI-Manager-Plus

⭐ 8 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/acer1204/ComfyUI-CivitAI-Manager-Plus) · 个人维护 · 中文 README

**ComfyUI 的模型管理插件：浏览 CivitAI 下载 LoRA 并一键接入工作流**

以 ComfyUI 自定义节点形式提供的模型管理工具：模型库提供封面卡片墙、搜索、收藏、标签、按基础模型筛选与重复文件检查，支持 LoRA、Checkpoint、VAE、ControlNet、Embedding 等多种模型类型；内置 CivitAI 浏览器可按名称/作者/标签搜索并一键下载，同时保存模型页示例图（最多 20 张）及其生成数据。提供 LoRA Loader Plus 节点在工作流内多 LoRA 加载与调参，支持从旧的 ComfyUI-Lora-Manager 迁移数据。安装依赖 ComfyUI Manager 或 git clone 到 custom_nodes。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CivitAI 浏览与一键下载，自动按基础模型/类型归档，支持断点续传
- 下载时同步保存示例图（最多 20 张）与生成数据，离线可用
- LoRA Loader Plus 节点：可搜索清单、开关、强度调节与排序，输出触发词
- 读取 ComfyUI-Lora-Manager 旧数据并补齐，保留自定义触发词与收藏

## 适用场景

- 在 ComfyUI 内集中管理本地 LoRA 与其他模型文件
- 从 CivitAI 搜索下载模型并保留示例图与提示词参数
- 把示例图的提示词与参数直接套用到当前工作流
- 多设备（手机）远程浏览模型库与加入工作流

## 场景标签

 · 领域:AI 图像生成工具/模型管理

## 证据(README 行号)

> L3: 在 ComfyUI 裡管理 LoRA 與其他模型：看得到封面、找得到檔案、從 CivitAI 下載時連範例圖一起存好，再一鍵加入工作流。
> L23: - **模型庫**：封面卡片牆、搜尋、收藏、標籤、備註、基礎模型篩選；改名、移動、刪除、設為封面、找重複檔案、檢查更新。左側可以切換成按資料夾、作者或類型（style、character、concept…）瀏覽。支援 LoRA、C
> L28: - **節點「LoRA Loader Plus」**：一個節點載入多個 LoRA，直接在節點上搜尋、開關、調強度、排序。

## 星数曲线

```mermaid
xychart-beta
    title "acer1204/ComfyUI-CivitAI-Manager-Plus 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2027-01-01 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `1209b46964ae` · [字段定义](../../DATASET.md)*
