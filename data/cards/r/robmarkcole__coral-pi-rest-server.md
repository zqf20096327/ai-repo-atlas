# robmarkcole/coral-pi-rest-server

⭐ 70 · Jupyter Notebook · MIT · 推送 2026-12-18 · [GitHub](https://github.com/robmarkcole/coral-pi-rest-server) · [官网](https://coral.ai/products/accelerator) · 个人维护

**树莓派上经 Coral 加速运行 tflite 模型并暴露 REST 检测接口**

在树莓派（或 Linux/Mac）上借助 Coral USB 加速棒对 tensorflow-lite 模型执行推理，并通过 REST API 在网络中提供目标检测结果。安装方式包括在 edgetpu-platforms 磁盘镜像中 git clone 后 pip 安装依赖，或直接运行 coral-app.py；支持注册为 systemd 服务开机自启。返回数据格式与 Deepstack 检测端点接近，可作为 Home Assistant 相关后端。作者注明 Coral 硬件配置存在诸多问题，并提供无需 Coral 的 fork。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 REST API 提供网络可访问的 tflite 目标检测推理
- 使用 Coral USB 加速棒进行硬件加速
- 返回数据格式兼容 Deepstack 检测端点，可作 Home Assistant 后端
- 支持 systemd 服务方式常驻运行

## 适用场景

- 在树莓派上统计房间内人数（约 1 FPS 处理）
- 为 Home Assistant 提供本地目标检测后端
- 用 Coral 加速棒在边缘设备跑自定义训练的 tflite 模型

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L2: Perform inference using tensorflow-lite deep learning models with hardware acceleration provided by a Coral usb acce
> L79: The data returned by the app is as close as possible in format to that returned by Deepstack object detection endpo

## 星数曲线

```mermaid
xychart-beta
    title "robmarkcole/coral-pi-rest-server 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-26"]
    y-axis "stars" 69 --> 71
    line [70, 70]
```

2026-12-19 70 → 2026-12-26 70（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6399796947da` · [字段定义](../../DATASET.md)*
