# microblink/blinkid-flutter

⭐ 85 · Dart · 推送 2026-11-04 · [GitHub](https://github.com/microblink/blinkid-flutter) · 组织维护

**为 Flutter 跨平台应用提供证件扫描的插件**

Microblink 提供的 BlinkID Flutter 插件，封装 Android/iOS 原生 SDK，用于在跨平台应用中捕获与解析身份证件。核心由 BlinkID 模块与带现成界面的 BlinkIDUX 包组成，扫描行为分为 Document Capture、MRZ、Barcode、VIZ 四个独立模块，支持摄像头实时扫描（performScan）与静态图片提取（performDirectApiScan），并提供文档类过滤、脱敏、质量检查等配置。初始化需有效的 license key（可申请免费试用）。README 注明完整功能建议使用原生 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个独立扫描模块：Document Capture、MRZ、Barcode、VIZ，可按需组合
- 摄像头扫描（performScan）与静态图片提取（performDirectApiScan）两种方式
- 支持文档类过滤、逐文档脱敏规则、模糊/眩光/倾斜质量检查
- 提供示例应用演示配置与结果获取

## 适用场景

- 在 Flutter 应用中集成身份证/护照/签证扫描与信息提取
- KYC 与用户注册流程中的证件采集
- 从相册静态图片提取证件正反面信息
- 仅扫描 MRZ 或独立条形码（PDF417/QR）的场景

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5: The BlinkID SDK is a comprehensive solution for implementing secure document scanning on the Flutter cross-platform.
> L6: It offers powerful capabilities for capturing and analyzing a wide range of identification documents. The Flutter pl
> L20: A valid license key is required to initialize the BlinkID plugin. A free trial license key can be requested after r

## 星数曲线

```mermaid
xychart-beta
    title "microblink/blinkid-flutter 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-12-09", "2026-12-10"]
    y-axis "stars" 83 --> 86
    line [84, 85, 85]
```

2026-11-11 84 → 2026-12-10 85（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3ca8bdbe6563` · [字段定义](../../DATASET.md)*
