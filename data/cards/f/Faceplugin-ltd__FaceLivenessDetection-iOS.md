# Faceplugin-ltd/FaceLivenessDetection-iOS

⭐ 20 · Swift · 推送 2026-11-27 · [GitHub](https://github.com/Faceplugin-ltd/FaceLivenessDetection-iOS) · [官网](https://faceplugin.com/face-liveness-detection/) · 组织维护

**iOS 端侧人脸活体检测与防伪 SDK，面向 KYC 身份核验**

面向 KYC 与远程身份核验的 iOS 端侧活体检测引擎：单帧被动活体打分，以及先防伪门控再引导动作序列（眨眼/微笑/转头）的主动活体，检测打印照片、视频回放、3D 面具与 deepfake 类攻击。全部处理在 iPhone 本地完成，生物特征数据不出设备；按 ISO/IEC 30107-3 做过内部测试。仓库含引擎框架（从 Releases 下载）、生命周期管理 Kit、主动活体界面与演示 App，离线许可证绑定 bundle id。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 被动活体单帧打分与主动挑战序列双重防伪机制
- 随机化挑战顺序与门控前置以抵抗回放攻击
- 全部处理在设备本地，无云端依赖
- 提供 Swift 接口与 @objc 桥接两种接入方式

## 适用场景

- 在 App 内集成人脸活体检测完成 KYC 流程
- 识别打印照片、视频回放与 3D 面具等冒用攻击
- 无网络或对数据合规有要求的本地身份核验场景

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L27: FacePlugin **Face Liveness Detection SDK for iOS** is a fully on-device anti-spoofing engine for KYC and remote ide
> L31: - **Passive** — the engine scores a single frame. Nothing is asked of the user.
> L34: All processing stays on the iPhone. **No** biometric data leaves the device.

## 星数曲线

```mermaid
xychart-beta
    title "Faceplugin-ltd/FaceLivenessDetection-iOS 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-12-12", "2026-12-20"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-21 18 → 2026-12-20 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4daebb53de39` · [字段定义](../../DATASET.md)*
