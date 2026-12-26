# wew571/Live-Trans

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/wew571/Live-Trans) · 个人维护

**Windows 本地屏幕/漫画/游戏日英翻译越南语工具**

面向 Windows 的本地翻译应用：识别屏幕上的日文或英文文字，在原位置叠加显示越南语翻译。提供屏幕区域扫描（1-3 区）、指定窗口翻译、Frida Text Hook 直接读取游戏文本（支持 Ren'Py、Kirikiri、Unity、Unreal 等多种引擎）三种文字获取方式；OCR 用 PP-OCRv6，翻译用 CTranslate2 转换的本地模型与 Qwen Vision（llama.cpp），安装全部模型与库后可离线运行。另有游戏词典、固定台词脚本、对话上下文、系统监控 HUD 等功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕区域/窗口/Text Hook 三种文字获取方式
- PP-OCRv6 + CTranslate2 + Qwen Vision 全本地处理，可离线翻译
- Frida Text Hook 支持 Ren'Py/Kirikiri/Unity/Unreal 等多种引擎并检测 Anti-Cheat
- 游戏词典固定人名写法与固定台词脚本直出

## 适用场景

- 读日语漫画时实时看越南语翻译
- 玩未本地化的日文游戏时翻译对话和字幕
- 看带日英字幕的视频内容

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: Live Trans là ứng dụng Windows nhận dạng chữ tiếng Nhật hoặc tiếng Anh trên màn hình và hiển thị bản dịch tiếng Việt
> L14: - **Xử lý trên máy** — ảnh chụp và văn bản được xử lý bằng mô hình cục bộ, hỗ trợ tăng tốc giải mã Qwen 4B (**DFlas
> L77: 1. Bấm **Cài nhanh Flash**. Live Trans cài các thư viện Python của dự án, PP-OCRv6 Small (Det và Rec), Mitsua ElanM

## 星数曲线

```mermaid
xychart-beta
    title "wew571/Live-Trans 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `c81cadda0bcd` · [字段定义](../../DATASET.md)*
