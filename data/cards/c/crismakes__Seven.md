# crismakes/Seven

⭐ 114 · Swift · MIT · 推送 2026-12-14 · [GitHub](https://github.com/crismakes/Seven) · [官网](https://appseven.top/) · 个人维护 · 中文 README

**原生 macOS 菜单栏工具：AI 翻译、截图标注、长截图与本机 OCR**

基于 AppKit 的原生 macOS 菜单栏应用，整合选区/输入/截图翻译、截图区域标注、滚动长截图拼接、悬浮钉图与离线 OCR。翻译服务支持 Apple Translation、有道、Google 及自定义端点的 LLM 服务，并可配置自定义提示词；OCR 默认走本机 Apple Vision，可选切换到具备视觉能力的模型端点。提供 seven:// URL scheme 与 PopClip、Raycast、快捷指令集成。需 macOS 14+，需授予辅助功能与屏幕录制权限，支持 Homebrew 安装与源码构建。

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

- 选区/输入/截图三种翻译模式，支持原位翻译替换
- Apple Vision 离线 OCR，可选切换 AI 视觉模型端点
- 滚动长截图 60fps 拼接与非破坏性标注
- seven:// URL scheme，集成 PopClip/Raycast/快捷指令

## 适用场景

- 阅读外文内容时随时划词或截图翻译
- 截图后加箭头、编号标注再导出分享
- 提取图片或字幕中的文字并粘贴使用
- 把长网页拼接成一张长图保存

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  A native macOS menu bar utility for AI translation, screenshot annotation, and on-device OCR.
> L22: Seven brings the everyday screen workflows that naturally connect—translation, screenshots, annotations, pinning, a
> L66: - **On-device OCR and smart layout** — Apple Vision recognizes text offline, with direct selection on the original 

## 星数曲线

```mermaid
xychart-beta
    title "crismakes/Seven 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 73 --> 117
    line [76, 84, 89, 100, 111, 114]
```

2026-12-10 76 → 2026-12-17 114（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `edcb289edbf4` · [字段定义](../../DATASET.md)*
