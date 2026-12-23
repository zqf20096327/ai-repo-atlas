# thesnarkitecht/rembrandt

⭐ 231 · C++ · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/thesnarkitecht/rembrandt) · 个人维护

**免费的跨平台照片编辑器：本地 AI 编辑替代订阅模式**

面向 macOS/Windows/Linux 的照片编辑与图库软件，覆盖 RAW 处理、蒙版、HDR 合成、Super Resolution、AI 降噪、批量处理与相册管理。关键机制包括：自然语言与语音编辑指令（由本机 36 MB Needle 3 模型解析，关闭 AI 后仍可用）、设备端 CLIP 语义搜索、编辑结果以 XMP sidecar 保存且不改动原图。提供安装包、install.sh 脚本与自托管服务端（单二进制，浏览器访问）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文字/语音驱动编辑：输入描述实时预览效果，由 36 MB 本地 Needle 3 模型解析
- RAW 解码、HDR 合成、Super Resolution 2×/4×、AI 降噪均可在 GPU 上运行
- 设备端 AI：主体/深度蒙版、图像修复（inpainting，Apple silicon 走 Neural Engine）、CLIP 语义搜索
- 编辑以标准 XMP 保存，原图不改；支持自托管为浏览器可访问服务

## 适用场景

- 在本地管理并编辑大量相机 RAW 照片
- 通过自然语言描述完成影调与色彩调整
- 为照片库做语义搜索而无需手工打关键词
- 将照片库放在一台机器上，从局域网其他设备用浏览器编辑

## 场景标签

`语义搜索` `图像视频处理` · 领域:知识与检索

## 证据(README 行号)

> L5:  A free photo editor for macOS, Windows and Linux.
> L79:  Needle 3, a 36 MB language model that runs on your
> L116:  turn AI off altogether: its tools disappear and no model is downloaded or run.

## 星数曲线

```mermaid
xychart-beta
    title "thesnarkitecht/rembrandt 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 211 --> 232
    line [212, 214, 216, 217, 218, 219, 220, 221, 223, 224, 227, 226, 227, 228, 230, 231, 231]
```

2026-11-24 212 → 2026-12-23 231（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a329ca428618` · [字段定义](../../DATASET.md)*
