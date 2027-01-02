# yhyh0000/ai-wardrobe-3d

⭐ 23 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/yhyh0000/ai-wardrobe-3d) · [官网](https://yhyh0000.github.io/ai-wardrobe-3d/) · 个人维护 · 中文 README

**个人 3D 电子衣柜小程序：拍照入库、生成 3D 模型与 AI 试衣**

由微信小程序前端与 Python FastAPI 后端组成的电子衣柜系统：衣物拍照后自动抠图并提取主色与季节标签，可生成 .glb 格式真 3D 模型在小程序 xr-frame 中 360° 旋转展示，支持穿搭台自由搭配、OOTD 穿搭日历记录穿着频次，以及接入 OpenAI 兼容多图生图接口或本地 GPU 节点实现 AI 虚拟试衣。提供一键启动脚本与 Docker Compose 部署，数据以 SQLite 持久化。采用 PolyForm Noncommercial 协议，商用需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拍照自动去背，可选 rembg 升级深度学习精细抠图
- 1 秒生成 .glb 真 3D 模型，小程序 xr-frame 360° 渲染
- AI 虚拟试衣：OpenAI 兼容多图生图接口或本地 GPU 节点（CatVTON）
- 云端 3D 建模可选 Tripo 或腾讯混元

## 适用场景

- 把衣服拍照入库，用 3D 模型管理自己的衣柜
- 每天记录穿搭做 OOTD 日历
- 用 AI 生图预览衣服上身的虚拟试穿效果
- DIY 实景衣帽间搭配展示

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: **微信小程序 + Python FastAPI 的轻量级 3D 数字衣帽间**
> L34: |👗 **自由穿搭台 & AI 试衣**|画布自由拖拽搭配，支持接入 OpenAI 兼容多图生图接口或本地 GPU 节点实现 AI 试衣|
> L43: |**完整开源版（本地 / Docker）**|个人长期使用或二次开发|拍照自动去背、AI 熨平、1 秒生成 `.glb` 3D 模型、AI 虚拟试衣、SQLite 持久化|

## 星数曲线

```mermaid
xychart-beta
    title "yhyh0000/ai-wardrobe-3d 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-12-30 22 → 2027-01-02 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `2b70a8278de3` · [字段定义](../../DATASET.md)*
