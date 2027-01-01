# 6Robert123/cmp100-100-unlock

⭐ 32 · C · MIT · 推送 2026-12-16 · [GitHub](https://github.com/6Robert123/cmp100-100-unlock) · 个人维护 · 中文 README

**Linux 下将 NVIDIA CMP 100-100 显存解锁至 12 GiB 的补丁工具**

针对 NVIDIA CMP 100-100（10de:15c2，GP100）的 Linux 运行时补丁：不触碰 SPI 与 VBIOS，通过 systemd 开机单元在每次启动时重新应用，将显存从 6 GiB 提升到 12 GiB 并启用 PCIe Gen2，另提供实验性的链路宽度（--width）扩宽步骤。以 Python 控制器加现场编译的小型 C 助手形式运行，需 Linux x86_64、systemd、Python 3.8+ 与 NVIDIA 驱动。状态断电即失，卸载可用 --remove 还原。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 不改写 SPI/VBIOS，开机单元每次启动重新应用补丁，--remove 可完整还原
- 支持全卡（--all）或按 PCI 地址选择目标卡，附带校验状态服务（链路/容量/CUDA 拷贝测试）
- 实验性 --width 链路扩宽至 x16/x8，区分焊有耦合电容与原厂卡并给出稳定性边界
- 提供单文件 .sh 运行方式，glibc 较旧时在机器上从内嵌源码构建助手

## 适用场景

- 把手头的 CMP 100-100 矿卡改成 12 GiB 显存用于本地 LLM 推理
- 组建低成本 GP100 双卡推理环境（README 报告两卡跑 Qwen 约 32 tok/s）
- 在 Proxmox VM 或物理机上研究 GP100 显存初始化与 PCIe 链路行为

## 场景标签

 · 领域:硬件/系统工具

## 证据(README 行号)

> L1: # 🔓 NVIDIA CMP 100-100 patch (GP100, Linux)
> L5: Hi, I'm **6Robert123** 👋 This is a volatile Linux patch for the NVIDIA CMP 100-100 (`10de:15c2`, GP100). SPI and VBI
> L76: Linux x86_64 with systemd, Python 3.8+, the NVIDIA driver (`nvidia-smi`), a C compiler (`gcc` and `cc`, `build-esse

## 星数曲线

```mermaid
xychart-beta
    title "6Robert123/cmp100-100-unlock 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16 --> 33
    line [17, 18, 19, 20, 21, 22, 23, 25, 27, 28, 32, 32]
```

2026-12-02 17 → 2027-01-01 32（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c0f2f8cab191` · [字段定义](../../DATASET.md)*
