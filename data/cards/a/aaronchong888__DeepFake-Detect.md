# aaronchong888/DeepFake-Detect

⭐ 164 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/aaronchong888/DeepFake-Detect) · [官网](https://deepfake-detect.com/) · 个人维护

**检测照片人脸伪造痕迹的网页工具与研究训练管线**

DFDetect 提供面向静态照片的换脸痕迹检测：网页端支持图片上传（JPEG/PNG ≤2 MiB）、截图裁剪公共头像、扫描 Bluesky 头像三种方式，逐人脸返回 0-1 分的 real_face_score；私域扫描不保存图像文件。另提供公开 REST API 与 MCP 工具端点（analyze_image_for_face_manipulation），响应含 model_version、人脸框与分数。仓库内含供研究者自行训练二分类器的 Python 管线：EfficientNet-B0 + MTCNN 人脸裁剪 + 80/10/10 数据划分，托管检测器则使用独立的 EfficientNet-B7 检查点。训练脚本依赖 Windows 风格路径与较旧 Keras API，依赖未严格锁定版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网页/桌面检查器逐人脸标记并输出模型分数
- 公开 API 与 MCP 端点，接受 base64 图像输入
- 训练管线：EfficientNet-B0、MTCNN 裁脸、80/10/10 划分
- 内置无上传样例与 46 次扫描的评估集展示失败模式

## 适用场景

- 检查社交平台头像照片是否存在伪造痕迹
- 通过 API 或 MCP 在自己的应用里调用图像扫描
- 研究者用自己的数据训练和评估假脸分类器

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: DFDetect is a free web tool for checking still photos for signs of face manipulation. It marks the faces it finds an
> L46: For **MCP**, connect a client that supports stateless Streamable HTTP to `https://api.deepfake-detect.com/v1/upload
> L56: The public training example uses an ImageNet-initialized **EfficientNet-B0**, 128 × 128 RGB face crops, and a binar

## 星数曲线

```mermaid
xychart-beta
    title "aaronchong888/DeepFake-Detect 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-05"]
    y-axis "stars" 161 --> 165
    line [164, 162, 164, 164]
```

2026-11-02 164 → 2026-12-05 164（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `879b5781b11b` · [字段定义](../../DATASET.md)*
