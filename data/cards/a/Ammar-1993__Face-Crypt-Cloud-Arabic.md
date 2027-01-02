# Ammar-1993/Face-Crypt-Cloud-Arabic

⭐ 16 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Ammar-1993/Face-Crypt-Cloud-Arabic) · [官网](https://face-crypt-cloud-184918603595.us-central1.run.app) · 个人维护

**用面部识别替代密码的云登录系统，面向阿拉伯语/英语用户**

基于 Flask 的云端无密码生物识别认证系统：通过摄像头采集人脸，用 dlib 提取 128 维特征编码，经 Fernet（AES-128+HMAC-SHA256）加密后存入 Firestore，匹配在服务器内存完成且不存储原始图像。含三层活体检测（拉普拉斯模糊分析、MediaPipe 主动挑战、MiniFASNetV2 ONNX 反欺骗）、限流锁定、防枚举、管理员仪表盘、审计日志、WebAuthn/Passkey、AR/EN 双语界面。作为毕业设计项目提供，Docker 与本地 venv 两种部署方式，需自备 Firebase 服务账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- dlib 128 维人脸编码 + Fernet 加密存储，不保留原始图像
- 三层活体检测：静态照片/重放/3D 面具欺骗分别对应不同防御层
- Flask-Limiter 限流、账户软/硬锁定与统一 403 防枚举响应
- 34 个 pytest 测试覆盖认证流、活体、审计分页与 WebAuthn

## 适用场景

- 为 Web 应用接入无密码人脸登录
- 需要审计追踪与账户锁定策略的身份认证场景
- 阿拉伯语/英语双语用户的生物识别门户

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L20: The system works by capturing a live image of the user via webcam, extracting precise biometric face encodings usin
> L26: * 🕵️ **Multi-Layer Liveness Detection:** Detects static printed photos via Laplacian blur analysis, performs real-t
> L79: |**AI & Image Processing**|`face_recognition`, `dlib`, `opencv-python-headless`, `onnxruntime` (MiniFASNetV2 — Apac

## 星数曲线

```mermaid
xychart-beta
    title "Ammar-1993/Face-Crypt-Cloud-Arabic 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-04 14 → 2027-01-02 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a9f900e05bb3` · [字段定义](../../DATASET.md)*
