# paperlark/gpu-share-manager

⭐ 5 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/paperlark/gpu-share-manager) · 个人维护 · 中文 README

**零 root 的 Windows/Linux GPU 临时共享与沙箱隔离工具**

面向 GPU 资源借用场景的跨平台共享管理器：机主生成加密连接码，借用人通过原生终端或 VS Code Remote-SSH 连接指定显卡。安全机制包括 bubblewrap 沙箱目录隔离、/dev/nvidia 设备级硬分卡、systemd --user 到期强杀与 ChaCha20-Poly1305 加密连接码。内置 EasyTier 免装组网，可切换 Tailscale 或局域网直连，提供图形界面与 gpu-share CLI 双端实时显卡监控。Windows 提供安装包，Linux 提供一键脚本与离线 tar 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- bubblewrap 零 root 沙箱目录隔离与 /dev/nvidia 硬件级分卡
- 内置 EasyTier 组网免账号免装软件，支持 Tailscale 约 6 秒故障切换
- 授权到期或失联后 systemd --user 自动停止进程组
- 提供图形界面与 gpu-share CLI，命令支持 --json 与自定义 data-dir

## 适用场景

- 把实验室服务器上的显卡临时借给同学或同事用
- 个人多台机器之间按需共享闲置的 GPU 算力
- 不开放公网 SSH 端口的情况下远程接入训练机

## 场景标签

 · 领域:开发基础设施/深度学习算力共享

## 证据(README 行号)

> L14: **零 root、跨平台（Windows / Linux 互通）的 GPU 安全临时共享工具**：不改服务器 `sshd`、不开公网端口，直接给对方发一串加密连接码，即可用原生终端或 **VS Code Remote-SSH** 
> L83: - **文件全隔离**：`bubblewrap` 零 root 沙箱，借用人只能读写本次授权目录，完全看不到机主代码、数据与 `.ssh`。
> L135: MIT + No Claude (MITNC-1.0)

## 星数曲线

```mermaid
xychart-beta
    title "paperlark/gpu-share-manager 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `2094b2954c11` · [字段定义](../../DATASET.md)*
