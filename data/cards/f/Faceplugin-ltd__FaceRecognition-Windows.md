# Faceplugin-ltd/FaceRecognition-Windows

⭐ 10 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/Faceplugin-ltd/FaceRecognition-Windows) · [官网](https://faceplugin.com/face-recognition-sdk/) · 组织维护

**给需要本地人脸识别的开发者提供离线 1:1/1:N 识别的 Windows SDK**

完全本地运行的人脸识别引擎：克隆仓库后从 Releases 下载 Lite/Plus 运行时放入 lib\cpu\，pip 安装依赖即可在 8092 端口启动 HTTP API（无需先激活许可，识别类端点激活后解锁）。功能覆盖 1:N 识别（对本地 SQLite 图库返回排序候选）、1:1 验证、人脸检测（边界框/关键点/姿态/属性）与 ICAO 风格质量检查；附带 Gradio 本地演示界面、Swagger 文档、Postman 集合与 Python 进程内绑定（gallery.py）。许可离线且绑定机器码。仅支持 Windows x64、CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1:N 识别：一次注册，对任意照片返回排序候选列表
- 本地 REST API（8092）+ Python 进程内绑定 + Gradio 演示
- ICAO 风格人脸质量检查与可调决策阈值（请求级或全局）
- 全部处理与图库留在本机，生物特征数据不上传

## 适用场景

- 门禁/考勤系统的人脸识别接入
- 银行 eKYC 与身份验证流程的本地部署
- 在自有应用中集成人脸检测、比对与质量检查接口

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L26: FacePlugin **Face Recognition for Windows** is a fully on-premise biometric engine for KYC, access control, attenda
> L32: **Windows** product: native x64 runtime, a local HTTP API with interactive Swagger docs, and a Gradio demo covering
> L69: |1|Windows 10/11 **x64**, Python 3.10+|

## 星数曲线

```mermaid
xychart-beta
    title "Faceplugin-ltd/FaceRecognition-Windows 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-06 10 → 2026-12-08 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f74ca9cf160c` · [字段定义](../../DATASET.md)*
