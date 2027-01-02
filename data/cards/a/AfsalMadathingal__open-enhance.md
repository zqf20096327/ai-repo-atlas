# AfsalMadathingal/open-enhance

⭐ 3 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/AfsalMadathingal/open-enhance) · [官网](https://afsalmadathingal.github.io/open-enhance/) · 个人维护

**自托管 AI 语音增强 Web 应用，去除噪声与回声**

基于 FastAPI 的自托管语音增强服务：上传音视频文件或浏览器录音，服务器用 DeepFilterNet3、MossFormer2、Resemble Enhance、Demucs 等模型去除背景噪声、消除回声混响、恢复带宽并归一化响度（-16 LUFS），浏览器端用三个滑杆混合语音/音乐/背景后导出 WAV/MP3/FLAC/M4A/MP4。支持 MPS/CUDA/CPU 运行，数据不出本机，提供 REST API 与 Docker 镜像；无鉴权，公网部署需加反向代理。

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

- 多引擎管线：DeepFilterNet3/MossFormer2 降噪、WPE 去混响、Demucs 音乐分离
- 浏览器实时录音与三滑杆混合，服务端按同一公式渲染导出
- REST API、Docker 镜像、无前端构建步骤
- 录音不出自托管服务器，无上传上限与订阅

## 适用场景

- 清理播客、采访、网课、Zoom 会议录音的噪声与回声
- 为 YouTube 配音和有声书做语音增强
- 在本地局域网处理不愿上传第三方的录音

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: **Open Enhance** is a free, self-hosted **AI speech enhancer** and **podcast audio cleaner**, an open-source alterna
> L10: Upload an audio or video file, or **record your voice live in the browser**. The server **removes background noise*
> L35: - AI **noise reduction** and **noise suppression** (DeepFilterNet3, MossFormer2)

## 星数曲线

```mermaid
xychart-beta
    title "AfsalMadathingal/open-enhance 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ab07d420b58b` · [字段定义](../../DATASET.md)*
