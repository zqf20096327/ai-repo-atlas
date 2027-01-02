# The-Geek-Freaks/nvdriver-v100-overclock

⭐ 3 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/The-Geek-Freaks/nvdriver-v100-overclock) · [官网](https://thegeekfreaks.de) · 组织维护

**Linux 下解锁 Tesla V100 超 1530MHz 的开源内核驱动 fork**

基于 Rust 内核驱动 nvdriver 的 fork，通过回放原厂驱动的 PMU 启动序列、读取卡载固件的电压/频率曲线，使 Tesla V100 核心时钟最高达 1740 MHz、HBM2 显存 1107 MHz；时钟以 sysfs 文件形式可运行中调整，卸载模块即恢复出厂状态。README 给出 8 卡 vLLM 推理基准（较 NVIDIA 私有驱动最高 +13% tok/s）、功耗数据、逐卡种子捕获流程及宕机/重启风险说明。需 Rust 工具链与内核头文件自行编译，固件须从 NVIDIA 官方包提取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 触发卡载 PMU 固件的电压/频率曲线，最高 1740 MHz 核心 / 1107 MHz HBM2
- 时钟为 sysfs 文件，模型服务运行中可实时调整，卸载模块即恢复启动状态
- 注册原版设备号，nvidia-smi/CUDA/PyTorch/vLLM/Docker 容器无需改动即可运行
- Unraid 启动集成：启动失败自动回退 NVIDIA 驱动

## 适用场景

- 为 8 卡 V100 服务器提升本地 LLM 推理吞吐
- 在 Unraid/homelab 环境替代 NVIDIA 私有内核驱动超频 V100
- 以 sysfs 参数在功耗与 token 速度间调节运行点

## 场景标签

 · 领域:GPU 驱动/系统工具

## 证据(README 行号)

> L17: nvdriver, the open-source Rust kernel
> L24: - **Drop-in.** `nvidia-smi`, CUDA, PyTorch, vLLM and Docker containers created
> L36: Workload: DeepSeek V4.1 Flash in 3-bit GGUF quantisation with a draft model

## 星数曲线

```mermaid
xychart-beta
    title "The-Geek-Freaks/nvdriver-v100-overclock 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a7c34f24b62e` · [字段定义](../../DATASET.md)*
