# 实验 3：三路由器互联组网与路由配置

使用 **Cisco Packet Tracer** 搭建包含 3 台路由器、3 台交换机、3 台主机的跨子网互联拓扑，完成广域网串口模块扩充、Cisco IOS 命令行配置、RIP v2 动态路由收敛以及手工静态路由优先级验证。

## 文件清单

- [topology.pkt](./topology.pkt) — Cisco Packet Tracer 仿真工程文件
- [router-cli-config.txt](./router-cli-config.txt) — 三台 1841 路由器完整一键 CLI 配置脚本（特权密码已脱敏为演示值 `labpass123`）
- [images/topology-subnet-plan.png](./images/topology-subnet-plan.png) — 三路由器互联拓扑与子网划分规划图

---

## 网络拓扑与子网规划

![三路由器互联网络拓扑与子网规划图](./images/topology-subnet-plan.png)

### 设备清单与连线规范

- **设备**：3 台 Cisco `1841` 路由器（每台关机后加装 1 块 `HWIC-2T` 双串口模块再开机）、3 台 `2950-24` 交换机、3 台 PC。
- **连线**：
  - 路由器 `FastEthernet0/0` ↔ 交换机、交换机 ↔ PC：直通双绞线（568B）。
  - 路由器 ↔ 路由器：广域网串口线（Serial DCE/DTE，HDLC 封装；带时钟标志的 DCE 端配置 `clock rate 64000`）。

### IP 地址与子网规划表

| 设备 / 接口 | 所属子网 | IP 地址 | 子网掩码 | 说明 / 对端 |
| :--- | :--- | :--- | :--- | :--- |
| `Router1 f0/0` | `10.10.1.0/24` | `10.10.1.1` | `255.255.255.0` | 接 `Switch1`（`PC1` 网关） |
| `Router1 s0/1/0` | `10.10.2.0/24` | `10.10.2.1` | `255.255.255.0` | 接 `Router2 s0/1/0`（`10.10.2.2`） |
| `Router1 s0/1/1` | `10.10.3.0/24` | `10.10.3.1` | `255.255.255.0` | 接 `Router3 s0/1/0`（`10.10.3.2`） |
| `Router2 f0/0` | `10.10.5.0/24` | `10.10.5.1` | `255.255.255.0` | 接 `Switch0`（`PC0` 网关） |
| `Router2 s0/1/0` | `10.10.2.0/24` | `10.10.2.2` | `255.255.255.0` | 接 `Router1 s0/1/0`（`10.10.2.1`） |
| `Router2 s0/1/1` | `10.10.4.0/24` | `10.10.4.1` | `255.255.255.0` | 接 `Router3 s0/1/1`（`10.10.4.2`） |
| `Router3 f0/0` | `10.10.6.0/24` | `10.10.6.1` | `255.255.255.0` | 接 `Switch2`（`PC2` 网关） |
| `Router3 s0/1/0` | `10.10.3.0/24` | `10.10.3.2` | `255.255.255.0` | 接 `Router1 s0/1/1`（`10.10.3.1`） |
| `Router3 s0/1/1` | `10.10.4.0/24` | `10.10.4.2` | `255.255.255.0` | 接 `Router2 s0/1/1`（`10.10.4.1`） |
| `PC1` | `10.10.1.0/24` | `10.10.1.2` | `255.255.255.0` | 默认网关 `10.10.1.1` |
| `PC0` | `10.10.5.0/24` | `10.10.5.2` | `255.255.255.0` | 默认网关 `10.10.5.1` |
| `PC2` | `10.10.6.0/24` | `10.10.6.2` | `255.255.255.0` | 默认网关 `10.10.6.1` |

---

## 核心配置要点（以 `Router1` 为例）

三台路由器的完整配置见 [router-cli-config.txt](./router-cli-config.txt)：

```text
enable
configure terminal
hostname Router1
enable secret labpass123

interface FastEthernet0/0
 ip address 10.10.1.1 255.255.255.0
 no shutdown
exit

interface Serial0/1/0
 ip address 10.10.2.1 255.255.255.0
 encapsulation hdlc
 bandwidth 64
 clock rate 64000
 no shutdown
exit

interface Serial0/1/1
 ip address 10.10.3.1 255.255.255.0
 encapsulation hdlc
 bandwidth 64
 clock rate 64000
 no shutdown
exit

! 启用 RIP v2 动态路由并关闭自动汇总
router rip
 version 2
 no auto-summary
 network 10.10.1.0
 network 10.10.2.0
 network 10.10.3.0
exit

! 配置手工静态路由（管理距离 1，优先级高于 RIP 的 120）
ip route 10.10.5.0 255.255.255.0 10.10.2.2
ip route 10.10.6.0 255.255.255.0 10.10.3.2
end
write memory
```

> 若某串口为 DTE 端，输入 `clock rate 64000` 时 Cisco IOS 会提示 `This command applies only to DCE interfaces`，属正常现象，不影响其余配置。

---

## 验证方法与结论

1. **查看接口与路由表**：在路由器特权模式下执行 `show ip interface brief` 与 `show ip route`。
   - 仅开启 RIP v2（`no auto-summary`）时，非直连网段以 `R [120/1]` 写入路由表。
   - 补充手工静态路由后，对应网段由 `R [120/1]` 替换为 `S [1/0]`，验证了静态路由管理距离更小（`1 < 120`）、优先被路由表采用的机制。
2. **端到端连通性测试**：在 `PC1 (10.10.1.2)` 命令行执行 `ping 10.10.5.2` 与 `ping 10.10.6.2`，跨子网全网互通（丢包率 0%）。
