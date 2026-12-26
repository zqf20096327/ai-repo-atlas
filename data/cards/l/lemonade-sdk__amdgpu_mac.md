# lemonade-sdk/amdgpu_mac

⭐ 11 · C · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/lemonade-sdk/amdgpu_mac) · 组织维护

**在 Apple Silicon Mac 上运行 Linux amdgpu 驱动，通过雷电外接 AMD GPU**

将未修改的 Linux 上游 amdgpu/amdkfd、TTM、DRM 内核源码编译进 macOS 的 DriverKit 系统扩展，配合 linuxu 用户态内核 API 实现层，使 Apple Silicon Mac 能通过 Thunderbolt 驱动 AMD Radeon GPU 并提供 HSA 计算运行时。面向需要在 Mac 上使用 AMD GPU 计算/推理的开发者。状态为 alpha，实测 GPU 仅 Radeon AI PRO R9700；安装需 Apple 开发者团队的 DriverKit 签名授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 上游 Linux 驱动源码钉定单一 commit 编译，带源码校验器验证改动
- 安装 HSA 运行时（libhsa-runtime64.dylib），HSA 客户端无需配置即可发现
- 提供 amdgpu_top 同款遥测读取与 macOS 统一日志事件
- Vulkan/RADV 构建路径进行中，llama.cpp Vulkan 后端可对接

## 适用场景

- 在 Apple Silicon Mac 上通过雷电外接盒使用 AMD GPU 做 GPU 计算
- 为本地 LLM 推理引擎提供 macOS 上的 AMD GPU 驱动
- 监控外接 Radeon GPU 的负载、时钟、温度与显存占用

## 场景标签

 · 领域:系统/驱动与 GPU 基础设施

## 证据(README 行号)

> L5: AMD Radeon GPUs over Thunderbolt on Apple Silicon Macs, driven by the same
> L25: MES-scheduled user queues. The goal is that GPU software written for
> L77:  llama.cpp's Vulkan backend builds against it. See

## 星数曲线

```mermaid
xychart-beta
    title "lemonade-sdk/amdgpu_mac 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-24 11 → 2026-12-26 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `807264aa9ce7` · [字段定义](../../DATASET.md)*
