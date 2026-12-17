# nodemode-dev/Comfy-FormBridge-Suite

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/nodemode-dev/Comfy-FormBridge-Suite) · [官网](https://formai.tools/download/?utm_source=github) · 组织维护

**让 Form 系列应用调用自有 ComfyUI 服务器的节点包**

ComfyUI 自定义节点包，为应用提供稳定版本化的方式使用用户已运行的 ComfyUI 服务器：应用上传图片、帧序列或视频，选择 15 个内置工作流之一，通过 /formbridge/v1 路由获取带实时进度与预览的结果。内置握手协议报告版本、设备与内存配置，就绪检查列出缺失模型及放置路径；提供 12 个节点（遮罩、合成、HDR 匹配、关键帧引导等），经 ComfyUI 自身队列执行任务，支持取消、相同任务复用与显存不足重试。面向 Form apps（formvis/formVFX/formcut/formwav），也开放给遵循契约的其他客户端。需 ComfyUI 0.46.0+，模型需自行从源下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个内置工作流覆盖图像修复/补绘/重打光、分割、放大、视频清理/动画/HDR 等
- 握手协议报告包版本、ComfyUI 版本、设备与内存配置
- 就绪检查列出缺失模型及本机确切路径
- 不新增登录、不开新端口、不下载任何模型

## 适用场景

- 在 Form 系列图像/视频/音频应用中使用自己的本地 ComfyUI 服务器生成结果
- 为自定义客户端按 CONTRACT.md 契约接入 ComfyUI 工作流
- 批量执行图像修复、物体分割、视频去遮罩与 HDR 转换等任务

## 场景标签

`图像生成` `图像视频处理` `目标检测` · 领域:内容生成

## 证据(README 行号)

> L3: A ComfyUI custom node pack that gives apps a stable, versioned way to use your own ComfyUI server. An app sends a pi
> L12: The pack adds its own routes under `/formbridge/v1` on the ComfyUI server you already run. It adds no sign-in, open

## 星数曲线

```mermaid
xychart-beta
    title "nodemode-dev/Comfy-FormBridge-Suite 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-14", "2026-12-17"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-17 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `691d2566b47d` · [字段定义](../../DATASET.md)*
