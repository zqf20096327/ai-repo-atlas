# Lng-ux/openwebui-comfyui-local

⭐ 3 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Lng-ux/openwebui-comfyui-local) · 个人维护 · 中文 README

**把 ComfyUI 接成 Open WebUI 模型的纯本地文生图方案**

本仓库提供一个 Open WebUI 的 Pipe（manifold）函数，把 ComfyUI 的 checkpoint × 4 种比例声明为模型下拉条目，用户在类 ChatGPT 界面输入提示词后经 /prompt 出图，支持图生图与手机局域网访问。核心是 pipe/xiaoyu_img.py 一个文件，附 API 格式工作流 JSON 与启动脚本。限制：仅测试 Open WebUI 0.13.x + ComfyUI 0.45.x，比例固定 4 档，轮询 /history 无进度百分比，依赖 Windows + NVIDIA 显卡环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pipe 函数将 checkpoint × 4 种比例声明为模型下拉条目，换模型不需改代码
- 支持文生图与图生图（上传参考图，denoise 0.6）
- 图片以 URL 返回（浏览器直连 ComfyUI /view），消息体小且随出随显
- 实测 RTX 5060 Laptop 8GB 显存运行 SDXL，单张约 25~30 秒

## 适用场景

- 在局域网内用手机浏览器调用本地 ComfyUI 生图
- 给不会节点操作的用户提供一个输入即出图的界面
- 8GB 显存设备上本地跑 SDXL 文生图/图生图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: > 把 **ComfyUI** 接成 **Open WebUI** 里的一个"模型"：选好比例，打字，回车，出图。
> L27: |桥|一个 Open WebUI **Pipe 函数**（`pipe/xiaoyu_img.py`）|把 ComfyUI 的 checkpoint × 比例声明成"模型"，收到消息就去 `/prompt` 出图|
> L170: **0. 需要**：Windows + NVIDIA 显卡（本机 8GB 显存跑得动 SDXL）、ComfyUI 便携版、一个 `.safetensors` 模型。

## 星数曲线

```mermaid
xychart-beta
    title "Lng-ux/openwebui-comfyui-local 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `98547ede7af8` · [字段定义](../../DATASET.md)*
