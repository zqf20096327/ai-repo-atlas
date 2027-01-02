# Censrrr/Censr

⭐ 3 · Swift · 推送 2026-12-27 · [GitHub](https://github.com/Censrrr/Censr) · [官网](https://devpost.com/software/censr-oj7n35) · 组织维护 · 中文 README

**macOS 截图脱敏工具：本地检测并遮盖敏感信息**

原生 macOS 应用，在设备端检测截图中的敏感信息（验证码、账号、电话、地址、Cookie 等），用户可在分享前选择遮盖内容，导出为无可编辑遮罩层的扁平 PNG。检测由 Apple Vision 提供文本识别、人脸与二维码检测，文本识别失败时可回退本地 Tesseract；可选接入本机 Ollama 做二次审查，按受众（公众/技术支持）建议隐藏字段。需 macOS 14+，支持英文与简体中文界面，无需账号。单次仅编辑一张图像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Apple Vision 设备端文本/人脸/二维码检测，可选 Tesseract 回退
- 可选接入本机 Ollama 做字段分类与新区域提议（最多分类 80 个区域）
- 按受众规则（Public/Tech support）给出差异化的遮盖建议
- 导出前重扫高/中风险残留并就绪性检查

## 适用场景

- 分享 bug 报告或工单时隐藏验证码、账号等私密字段
- 公开交付聊天或转账截图时遮盖地址、电话、卡号
- 对外发布前检查截图是否仍有高风险信息残留

## 场景标签

 · 领域:隐私/桌面工具

## 证据(README 行号)

> L4: Censr finds sensitive details in screenshots on your Mac. You choose what to hide before sharing.
> L79: 1. **Find likely risks.** Apple Vision reads text and checks for faces and QR codes. Censr uses nearby labels and l

## 星数曲线

```mermaid
xychart-beta
    title "Censrrr/Censr 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6012f5929c2a` · [字段定义](../../DATASET.md)*
