# Computer Network Labs

计算机网络与网络安全基础实验归档，包含 **Cisco Packet Tracer 多路由器组网与路由配置**、**Wireshark 协议抓包分析与校园网监控架构设计** 两部分完整技术资料、配置文件与脱敏样本。

> 本仓库仅保留纯技术配置、架构图与匿名化后的实验样本，已去除个人与环境标识信息。

## 实验目录

| 实验 | 主题 | 核心技术 | 主要文件 |
| :--- | :--- | :--- | :--- |
| [Lab 3](./lab3-router-networking/) | 三路由器互联组网与路由配置 | Cisco IOS CLI、HWIC-2T 串口广域网、RIP v2 动态路由、手工静态路由优先级 | `topology.pkt`、`router-cli-config.txt`、拓扑规划图 |
| [Lab 4](./lab4-network-monitoring/) | 网络监控软件使用与架构方案设计 | Wireshark 协议分析（DNS / TCP / HTTP / IPv4）、旁路分光镜像（TAP/SPAN）、IDS/SIEM 监控架构 | `http-dns-tcp-sample.pcapng`（脱敏 12 包）、监控架构图 |

---

## 拓扑与架构预览

### 实验 3：三路由器互联网络拓扑与子网规划（`10.10.1.0/24 ~ 10.10.6.0/24`）

![实验3网络拓扑与子网规划图](./lab3-router-networking/images/topology-subnet-plan.png)

### 实验 4：高校校园网旁路网络监控与安全审计架构

![实验4校园网网络监控架构图](./lab4-network-monitoring/images/campus-monitoring-architecture.png)

---

## 复现工具

- **实验 3**：使用 **Cisco Packet Tracer** 直接打开 [lab3-router-networking/topology.pkt](./lab3-router-networking/topology.pkt)，或参考 [router-cli-config.txt](./lab3-router-networking/router-cli-config.txt) 复现三台路由器的完整 CLI 配置。
- **实验 4**：使用 **Wireshark** 打开 [lab4-network-monitoring/captures/http-dns-tcp-sample.pcapng](./lab4-network-monitoring/captures/http-dns-tcp-sample.pcapng) 查看完整 DNS + TCP 三次握手 + HTTP 301 重定向 + TCP 四次挥手过程（IP、MAC、域名及采集端信息已按 RFC 5737 匿名化并重算校验和）。
