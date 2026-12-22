# Faceplugin-ltd/FaceRecognition-LivenessDetection-ReactNative

⭐ 25 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Faceplugin-ltd/FaceRecognition-LivenessDetection-ReactNative) · [官网](https://faceplugin.com/face-recognition-sdk/) · 组织维护

**React Native 端侧人脸识别与活体检测 SDK，数据不出设备**

FacePlugin 提供的 React Native 插件，在设备本地运行人脸检测、1:1 验证、1:N 识别（返回排序候选列表）与被动活体反欺骗，另含质量、模板提取、相似度、裁剪等 API。仓库包含插件本体、Android/iOS 原生桥接和示例应用（五个标签页）。原生运行时从 GitHub Release 下载，演示内置离线 license，自有应用需按 applicationId/bundle id 向厂商申请密钥，需真机摄像头。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1:N 识别在设备端模板库上检索，人脸数据不出设备
- 被动活体反欺骗，支持摄像头流与静态图片
- 检测输出边界框、landmark、姿态、表情、年龄、性别等属性
- 离线 license 激活，绑定应用 id，激活后不联网

## 适用场景

- 金融类 App 的实名认证与人脸核身
- 门禁与考勤场景的本地 1:N 人脸比对
- 对隐私有要求的端侧活体检测接入

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L8: # FacePlugin Face Recognition + 1:N Identification + Liveness Detection — React Native (Fully On-Premise)
> L25: FacePlugin **Face Recognition + Liveness Detection for React Native** runs face recognition and passive liveness en
> L35: |**1:N identification** on a live camera feed|`startVideoWorker` · `syncVideoWorkerDatabase` · `addVideoWorkerFrame

## 星数曲线

```mermaid
xychart-beta
    title "Faceplugin-ltd/FaceRecognition-LivenessDetection-ReactNative 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-22"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-25 23 → 2026-12-22 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a52406ace9a2` · [字段定义](../../DATASET.md)*
