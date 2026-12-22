# 实验 4：Wireshark 协议分析与校园网监控架构设计

本实验包含两部分：基于 **Wireshark** 对真实 Web 访问流程（DNS 解析 → TCP 三次握手 → HTTP 请求/响应 → TCP 四次挥手）进行逐层协议分析，以及一套面向高校校园网的分层旁路网络监控与安全审计架构方案。

## 文件清单

- [captures/http-dns-tcp-sample.pcapng](./captures/http-dns-tcp-sample.pcapng) — 精筛后的 12 个完整通信数据包（已做 RFC 5737 IP/MAC/域名/主机指纹匿名化脱敏并重算 IPv4/UDP/TCP 校验和，可直接用 Wireshark 打开）
- [images/campus-monitoring-architecture.png](./images/campus-monitoring-architecture.png) — 高校校园网多层次网络监控与安全审计架构图

---

## 一、核心协议数据包逐层分析

脱敏样本 [http-dns-tcp-sample.pcapng](./captures/http-dns-tcp-sample.pcapng) 完整记录了客户端（`192.0.2.10`）经本地 DNS（`192.0.2.1`）解析目标域名 `www.test4.net.cn`（`198.51.100.80`）并发起一次 `HTTP/1.1` 访问的 12 个关键数据包。

### 1. DNS 域名解析（UDP 53）

- **DNS Query（Packet 1）**：客户端随机源端口 → `192.0.2.1:53`，Flags `0x0100`（标准递归查询），`Questions = 1`，请求 `www.test4.net.cn` 的 `Type A / Class IN` 记录。
- **DNS Response（Packet 2）**：`192.0.2.1:53` → 客户端原端口，Transaction ID 与请求一致，Flags `0x8180`（Standard query response, No error），在 Answers 段返回目标 IPv4 地址 `198.51.100.80`。

### 2. TCP 三次握手与四次挥手

| 阶段 | 方向（源端口 → 目的端口） | 关键标志位 (Flags) | 相对 Seq / Ack | 字段含义解析 |
| :--- | :--- | :--- | :--- | :--- |
| 第一次握手 | 客户端随机端口 → 80 | `SYN=1, ACK=0` (`0x002`) | `Seq=0, Ack=0` | 客户端发起建连请求，通告 MSS、窗口大小与 SACK 选项 |
| 第二次握手 | 80 → 客户端随机端口 | `SYN=1, ACK=1` (`0x012`) | `Seq=0, Ack=1` | 服务端同意建连并确认客户端 `Seq+1`，发送自身初始序列号 |
| 第三次握手 | 客户端随机端口 → 80 | `SYN=0, ACK=1` (`0x010`) | `Seq=1, Ack=1` | 客户端确认服务端 `Seq+1`，连接进入 `ESTABLISHED` 状态 |
| 第一次挥手 | 主动关闭方 → 对端 | `FIN=1, ACK=1` (`0x011`) | `Seq=u, Ack=v` | 声明本端数据发送完毕，请求释放该方向连接 |
| 第二次挥手 | 对端 → 主动关闭方 | `ACK=1` (`0x010`) | `Seq=v, Ack=u+1` | 确认收到 `FIN`，进入半关闭状态（`CLOSE_WAIT` / `FIN_WAIT_2`） |
| 第三次挥手 | 对端 → 主动关闭方 | `FIN=1, ACK=1` (`0x011`) | `Seq=w, Ack=u+1` | 对端发送完毕后也发出 `FIN` 请求释放反向连接 |
| 第四次挥手 | 主动关闭方 → 对端 | `ACK=1` (`0x010`) | `Seq=u+1, Ack=w+1` | 回复最终 `ACK`，主动方进入 `TIME_WAIT` 等待 `2MSL` 后彻底关闭 |

### 3. HTTP 请求/应答与 IPv4 首部结构

- **HTTP 请求与响应（Packet 6 / Packet 8）**：
  - 请求行与首部：`HEAD / HTTP/1.1`、`Host: www.test4.net.cn`、`Connection: close`。
  - 响应状态行与首部：`HTTP/1.1 301 Moved Permanently`，返回 `Location: https://www.test4.net.cn/` 与 `Strict-Transport-Security`（HSTS）强制跳转 HTTPS。
- **IPv4 数据报首部**：标准固定长度 20 字节（`Version=4`、`IHL=5`），核心字段包括 DSCP 区分服务、总长度（Total Length）、16 位标识（Identification）与分片标志（Flags）、生存时间（TTL）、上层协议号（`6` = TCP，`17` = UDP）、首部校验和及 32 位源/目的 IPv4 地址。

---

## 二、高校校园网网络监控与安全审计方案设计

![校园网网络监控架构图](./images/campus-monitoring-architecture.png)

### 1. 设计目标

针对高校校园网终端数量大、业务类型多（教务、教学、科研、宿舍及物联网终端）且人员流动性高的特点，采用**“生产转发平面与旁路监控平面逻辑隔离、纵深防御与全流量可追溯”**的架构，避免监控设备成为主干网单点故障，同时满足链路性能可视化、异常告警、取证溯源和合规留存需求。

### 2. 分层部署与旁路流量采集

1. **核心与出口全流量镜像**：在核心交换机与教育网/公网出口防火墙之间部署无源光分光器（Optical TAP）及交换机端口镜像（SPAN），将南北向出口流量与东西向核心流量 1:1 镜像至旁路监控平面。
2. **协议探针与入侵检测协同**：
   - 流量探针（Wireshark / Zeek）负责深度协议解析（TCP、DNS、HTTP/TLS 元数据）与会话还原，留存关键 PCAP 证据。
   - 入侵检测系统（Snort / Suricata）基于规则库实时识别端口扫描、暴力破解、C2 外联、异常 DNS 隧道与 Web 攻击特征。
3. **网管监测与接入层防护**：
   - 通过 Zabbix / Prometheus 基于 SNMPv3 采集核心/汇聚交换机与出口链路的带宽、CPU/内存利用率、错包率与时延抖动。
   - 宿舍区与教学楼接入层启用 **802.1X 实名准入认证**、**DHCP Snooping** 与 **动态 ARP 检测（DAI）**，从源头抑制私接路由与 ARP 欺骗。

### 3. 关键监控指标与分级告警策略

| 监控维度 | 核心监控指标 | 告警阈值示例 | 联动处置动作 |
| :--- | :--- | :--- | :--- |
| 链路与性能 | 出口带宽利用率、链路丢包率、核心设备 CPU | 带宽 `> 85%` 持续 5 min 或丢包率 `> 2%` | 通知值班运维并触发 QoS 限速策略 |
| 内网异常流量 | 单 IP 并发连接数、ARP 广播速率、端口扫描 | 单终端 10 s 内探测 `> 50` 个不同端口 | IDS 告警并联动准入系统自动隔离异常端口 |
| 核心业务安全 | 教务/门户 HTTP 5xx 比例、高频 SQL/XSS 载荷 | 命中攻击特征或响应时延 `> 3 s` | WAF/NGFW 自动封禁源 IP 并留存 PCAP 取证 |
| 域名与外联 | 恶意域名 DNS 解析、高危端口外联 | 命中威胁情报恶意域名库 | DNS 阻断解析并结合认证记录定位终端处置 |

### 4. 合规日志审计与运营闭环

依托 ELK（Elasticsearch + Logstash + Kibana）SIEM 平台统一汇聚防火墙会话日志、802.1X 认证日志、DNS 日志与 IDS 告警日志，落实网络日志留存不少于 **180 天（6 个月）**的合规要求，建立 `IP — MAC — 交换机端口 — 认证账号` 四维溯源索引，形成“**监测 → 预警 → 阻断 → 溯源 → 加固**”的安全运营闭环。
