# crismakes/Seven

⭐ 242 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/crismakes/Seven) · [官网](https://appseven.top) · 个人维护 · 中文 README

**macOS 菜单栏工具：AI 翻译、截图、录屏、剪贴板与本机 OCR**

面向 macOS 用户的原生菜单栏效率工具，将选区/输入/截图翻译、截图标注与贴图、滚动长截图、屏幕录制（MP4/GIF）、剪贴板历史与 Shelf 管理、离线 OCR 集成于一体。翻译服务内置 Apple Translation、有道、Google 与离线英汉词典，并可接入 OpenAI、Claude、Gemini、DeepSeek 等兼容 API；OCR 默认由 Apple Vision 在设备端离线完成，可选连接视觉模型重识别。提供 seven:// URL scheme、PopClip/Raycast/Shortcuts 集成，需 macOS 14+，辅助功能与屏幕录制权限需首次授权。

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

- 选区/输入/截图三种翻译方式，支持图像原位翻译覆盖与翻译替换
- Apple Vision 离线 OCR，多栏布局自动排序，可选视觉模型重识别
- 滚动截图拼接（最长 60,000 像素）与区域录屏导出 MP4/GIF
- seven:// URL scheme 与 PopClip/Raycast/Shortcuts 集成

## 适用场景

- 在任意应用中划词即时翻译并把译文写回原位
- 截图标注、脱敏遮挡敏感信息后发送给其他应用
- 整理剪贴板历史并用贴图置顶对照内容
- 离线提取图片文字并一键送入翻译

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  A native macOS menu bar utility for AI translation, screenshot annotation, clipboard management, and on-device OCR.
> L33: - **Multiple services, AI prompts, and history** — Apple Translation, Youdao, Google, and an offline English–Chines
> L81: - **On-device OCR and smart layout** — Apple Vision recognizes text offline, no internet needed. Select text direct

## 星数曲线

```mermaid
xychart-beta
    title "crismakes/Seven 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 60 --> 258
    line [76, 84, 89, 100, 111, 114, 117, 121, 125, 133, 137, 144, 157, 169, 181, 228, 237, 242, 242]
```

2026-12-10 76 → 2027-01-02 242（+166）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `93cc898ea67a` · [字段定义](../../DATASET.md)*
