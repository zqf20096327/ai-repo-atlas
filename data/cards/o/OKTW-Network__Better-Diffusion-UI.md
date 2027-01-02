# OKTW-Network/Better-Diffusion-UI

⭐ 9 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/OKTW-Network/Better-Diffusion-UI) · [官网](https://oktw-network.github.io/Better-Diffusion-UI/) · 组织维护 · 中文 README

**本機執行擴散生圖模型的網頁介面，電腦與手機皆可操作**

在本地執行 Stable Diffusion 類圖片生成模型的網頁介面，提供免安裝版，首次啟動自動建置獨立執行環境並下載 PyTorch。支援 NVIDIA/AMD/Intel 三類顯示卡自動偵測，依硬體等級提供 CPU Offload（Off/Model/Group/Sequential）與量化模型（FP8/INT8/W4A8）以適配不同 VRAM 容量，支援 torch.compile 加速。架構支援 SDXL、Anima、Anima 3.8B、MOSS-Image、Krea 2，可放入自訂模型與 LoRA，整合 Civitai 下載；提供區網 QR Code 手機遠端操作與 PNG 內嵌生成參數。需注意 Krea 2 主模型須先同意授權，量化不支援 GGUF。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NVIDIA/AMD/Intel 顯示卡自動偵測並搭配對應 PyTorch 環境
- 多級 CPU Offload（Off/Model/Group/Sequential）與 FP8/INT8/W4A8 量化模型支援
- 區網手機掃 QR Code 遠端操作，PNG 內嵌參數可一鍵還原
- 整合 Civitai 模型搜尋與下載，支援 kohya/ComfyUI/diffusers 格式 LoRA

## 适用场景

- 在本機用顯示卡執行文生圖模型生成圖片
- VRAM 較小的電腦上透過量化模型與 CPU Offload 生成
- 用手機透過區網連線操作電腦上的生圖服務
- 從 Civitai 下載模型與 LoRA 並統一管理

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: 在本機執行 AI 圖片生成模型，電腦與手機都能順手操作的網頁介面。
> L16: - **多架構與 LoRA 支援**：支援 SDXL、Anima、Anima 3.8B、MOSS-Image 與 Krea 2，也能直接放入自己的模型與 LoRA。

## 星数曲线

```mermaid
xychart-beta
    title "OKTW-Network/Better-Diffusion-UI 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 10
    line [3, 4, 6, 7, 8, 9, 9]
```

2026-12-14 3 → 2027-01-02 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `639ede44796b` · [字段定义](../../DATASET.md)*
