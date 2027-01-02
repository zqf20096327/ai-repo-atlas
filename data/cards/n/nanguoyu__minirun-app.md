# nanguoyu/minirun-app

⭐ 78 · Swift · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/nanguoyu/minirun-app) · [官网](https://minirun.dev/) · 个人维护

**在 Mac/iPhone 上从外置 SSD 流式运行超大 LLM 的本地应用**

Minirun 是原生 macOS 与 iOS 应用，读取存放在外置 NVMe SSD 上的模型权重，按用户设定的内存预算逐层（含路由器选中的专家）流入固定缓冲区交给 MLX 计算后释放，从而运行远超设备内存的开源模型，如 1.56 TB 的 Kimi K3 跑在 iPhone 16 Pro 上。容器是对已发布 checkpoint 的逐字节重打包（无重量化），运行前对文件做哈希校验，提示与遥测不离开设备；提供解码速率、每 token 读取字节等实时指标。Mac 通过签名 dmg 分发，iPhone/iPad 走 TestFlight（90 天过期），源码需 Xcode 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从外置 NVMe SSD 逐层流式读取权重，按用户设定的内存预算运行
- Kimi K3（2.8T 参数、1.56TB）可在 iPhone 16 Pro 上解码
- 运行前对照 Hugging Face 已发布目录做文件哈希校验
- 实时仪表：解码速率、每 token 读取字节、内存占用量

## 适用场景

- 在没有大内存的 Mac 或 iPhone 上本地对话超大开源模型
- 数据不出设备的前提下在手机上运行本地 LLM
- 用可控内存预算在消费级设备上测试 MoE 大模型

## 场景标签

 · 领域:本地 LLM 推理/端侧 AI

## 证据(README 行号)

> L22: Minirun is a native macOS and iOS app that runs open models whose weights are
> L25: small, fixed set of buffers, hands them to MLX
> L41:  from that verified set. Prompts, answers and telemetry never leave the device.

## 星数曲线

```mermaid
xychart-beta
    title "nanguoyu/minirun-app 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2027-01-02"]
    y-axis "stars" 70 --> 79
    line [71, 73, 74, 75, 76, 78, 78]
```

2026-12-04 71 → 2027-01-02 78（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d6ca90913c8f` · [字段定义](../../DATASET.md)*
