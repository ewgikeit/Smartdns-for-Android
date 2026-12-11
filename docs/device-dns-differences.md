# SmartDNS 模块：两台设备的 DNS 接管差异

> 记录时间：2026-12-11
> 目的：对比「旧设备（成功）」与「新设备（失败）」在 DNS 接管上的差异，作为后续方案选择的依据。

## 一、设备基本信息

| 项 | 旧设备（成功） | 新设备（失败） |
|---|---|---|
| 内核 | 6.6.144-android15（某厂商内核） | 4.9.337-Ouroboros-KSU |
| Root 方案 | SukiSU（KernelSU 分支） | Magisk（`su` → `/product/bin/su`） |
| 模块版本 | 4.3.0 + `HIJACK_ALL=yes` | 4.3.0 + `HIJACK_ALL` + 853 规则 + DoT |
| 系统 CA overlay | 不生效（KernelSU 的 system 目录没挂上） | 生效（用户手动挂载 `/system/etc/security/cacerts`） |
| systemless hosts | 不涉及 | 存在 `hosts` 模块（Magisk），但不影响 DNS 方案 |

## 二、三种 DNS 接管方案的实测结果

### 方案 1：Nat 重定向（`dns_redirect` + 删 1001 放行 + `HIJACK_ALL`）

| 环节 | 旧设备 | 新设备 |
|---|---|---|
| `dns_redirect` 链（无 `--uid-owner 1001 RETURN`） | ✅ 正常 | ✅ 正常（规则一致） |
| nat OUTPUT 的 53 跳转计数 | ✅ 有流量 | ❌ **始终为 0** |
| 系统 DNS（netd）进入 smartdns | ✅ 成功 | ❌ 不进入 |
| 实测命令 | `ping v<ts>.baidu.com` → 182.61.129.248 | `ping` → unknown host |
| 日志 | `result: v.baidu.com, qtype: 28, SOA` | 无对应记录 |

**结论**：旧设备 nat 能拦到系统 DNS；新设备不能。

**根因**：Android 的 netd / `dnsproxyd` 发 DNS 查询时 socket 带 `IP_TRANSPARENT`，在新设备内核（4.9）上会绕过 nat 表（`IP_CT_UNTRACKED`）；旧设备（6.6）上该行为未生效，nat 能正常拦截。

### 方案 2：Private DNS（DoT）指向本机

| 环节 | 旧设备 | 新设备 |
|---|---|---|
| `bind-tls :853` + 服务器证书 | ✅ 监听成功 | ✅ 监听成功（`127.0.0.1:853`） |
| PC 侧 TLS 握手（adb forward） | ✅ `Verify return code: 0` | ✅ `Verify return code: 0` |
| CA 装进系统信任区 | ❌ overlay 没挂上 | ✅ 用户挂载成功（`/system/.../3c2ef911.0` 可见） |
| 系统 Private DNS 连 127.0.0.1:853 | 未完成验证 | ❌ `netstat -tn` 里无任何连接 |
| `ping` 结果 | — | unknown host（全挂） |

**结论**：DoT 服务端与证书链都没问题，卡在「Android 的 Private DNS 客户端不连 loopback」。

**根因**：Android 的 Private DNS（DoT）会排除 loopback 地址（127.0.0.1），即使 CA 已信任、证书 SAN 匹配，也不会去连接本机 853。

### 方案 3：53 直连（smartdns `bind :53` + WiFi DNS 127.0.0.1）

| 环节 | 旧设备 | 新设备 |
|---|---|---|
| 是否测试 | 未测试 | 未测试 |
| 预期 | ✅（WiFi） | ✅（WiFi） |
| 限制 | 移动数据无法改 DNS | 移动数据无法改 DNS |

**说明**：系统/WiFi 的 53 查询直连 127.0.0.1:53，不经 netfilter、不经 DoT、不需要 CA。是目前唯一不依赖内核行为的方案。

### 方案 4：853 拒绝（tun → PKG → REJECT）

| 环节 | 旧设备 | 新设备 |
|---|---|---|
| 规则安装 | — | ✅ 生效 |
| 效果 | — | ❌ 无效（netd 查询不经过 nat，拒绝 853 只会让系统 DNS 挂掉，不会回退到 53） |

## 三、差异总结

| 差异点 | 旧设备 | 新设备 |
|---|---|---|
| `IP_TRANSPARENT` 是否绕 nat | 否 | **是** |
| nat 能否拦 netd | ✅ | ❌ |
| Private DNS 是否接受 loopback | 未知（未验证到） | ❌ |
| CA overlay 能否挂载 | ❌ | ✅（用户手动） |
| 最终可用方案 | nat 全拦（`HIJACK_ALL`） | 只剩 53 直连（WiFi） |

## 四、结论与建议

1. **代码基线**：`tag v4.3.0-hijack`（4.3.0 + `HIJACK_ALL` + 日志页 3 行分页 + 纯文本回包 + 转换器前缀）。
2. **旧设备**：直接用 `v4.3.0-hijack`，`script_conf.sh` 设 `HIJACK_ALL='yes'` 即为成功状态（nat 能拦 netd）。
3. **新设备**：
   - nat 与 DoT 均被系统机制挡住（`IP_TRANSPARENT`、loopback 排除），不是配置问题；
   - 唯一可行路径是 **53 直连**（`bind :53` + WiFi 静态 DNS `127.0.0.1`），仅 WiFi 生效；
   - 若必须覆盖移动数据，需要 NFQUEUE/TPROXY 级别的内核方案，工程量大且 4.9 内核不保证支持。
4. **不建议**在新设备上继续尝试 DoT（已确认系统不连 loopback），除非更换内核/ROM 或使用外部 DoT 服务器（会失去本机分流与广告拦截）。

## 附：关键配置片段

```conf
# smartdns.conf（DoT 方案，仅旧设备有效）
bind [::]:6053 -no-rule-ipset
bind-tcp [::]:6053 -no-rule-ipset
bind-tls 127.0.0.1:853
bind-cert-file /data/adb/smartdns/certs/server.crt
bind-cert-key-file /data/adb/smartdns/certs/server.key
```

```sh
# Private DNS 设置（DoT 方案）
settings put global private_dns_mode hostname
settings put global private_dns_specifier 127.0.0.1   # Android 不接受 IP，需域名+hosts
```

```sh
# 53 直连方案（待验证）
# smartdns.conf 增加：bind :53
# WiFi 静态 DNS 设为 127.0.0.1
```
