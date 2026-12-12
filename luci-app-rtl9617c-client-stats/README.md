# luci-app-rtl9617c-client-stats

可选 LuCI 概览增强：在「状态 → 概览 → DHCP 租约」表里追加四列

```
IPv6 地址 | 上传速度 | 下载速度 | 总流量（上 / 下）
```

数据来自 **硬件 hostpolice 计数器**（`/sys/kernel/debug/rtl9617c_te/hostpol`），
因此**在 L3 硬件流卸载开启时依然准确** —— 这是本挂件的核心价值：
conntrack / nlbwmon 这类软件记账在 offload 之后看不到流量，而 hostpol 是芯片自己数的。

## 设计要点

| 项目 | 做法 |
|---|---|
| 数据通道 | rpcd **ucode 进程内 RPC**（`luci.rtl9617c-client-stats`），不 fork 外部进程 |
| 锁存 | 优先单次写 `mib all`（需 `rtl9617c-immortalwrt@2f75670452` 及以上），失败自动回退逐条 `mib <idx>` |
| 速率 | 用累计 `rx`/`tx` 差分除以采样间隔，**不依赖会被其他轮询方清零的 `last_delta`** |
| 前端 | 独立文件 `view/status/include/41_*.js`，运行期包装 `40_dhcp` 单例，**不修改 feeds/luci 任何文件** |
| 排序兼容 | 包装表格实例的 `update()`：先移除本挂件注入的单元格再调用原实现，返回后重新注入 |
| 缓存 | 2.5 秒，与概览页 5 秒轮询配合，避免重复锁存 |

## 实测开销（PT1500-H10，22 台设备）

| 指标 | 数值 |
|---|---|
| 单次 `stats` | 6~8 ms（`mib all` 批量锁存） |
| 概览页轮询总开销 | 约 8 ms / 5 秒（整机 0.04%） |
| 整机 CPU | 4~5%（与不加挂件持平） |
| 速率准确度 | 与真实下载量对比误差 <1% |

## 行为说明

- `rx` = **上行**（主机 → 路由器），`tx` = **下行**（路由器 → 主机）
- 速率单位显示为 `B/s`、`KB/s`、`MB/s`、`GB/s`（**字节**，与网盘/浏览器口径一致）
- 总流量列显示 `上行 / 下行` 累计字节
- 每台设备最多显示 3 个 IPv6 地址：每个公网 /64 前缀一个、ULA 一个、链路本地一个
- 设备在 hostpol 中没有条目时（例如已被 QoS 移除），速率列显示 `0 B/s`，IPv6 列仍正常

## 安装

```sh
apk add --allow-untrusted luci-app-rtl9617c-client-stats-*.apk
# 或
opkg install luci-app-rtl9617c-client-stats_*.ipk
```

安装后强制刷新浏览器（`Ctrl+Shift+R`）。

## 卸载

```sh
apk del luci-app-rtl9617c-client-stats
```

`postrm` 会清理 LuCI 缓存并重载 rpcd，无需额外操作。

## 已知限制

- **排序箭头**：LuCI 的排序小三角样式只定义在 `bootstrap/cascade.css`，Argon 主题未包含该样式，
  因此 Argon 下点击表头能正常排序但没有箭头指示（bootstrap 主题下正常显示）
- 新列按字节数排序（`data-value`），不是按显示文本排序
- 需要内核提供 `hostpol` debugfs；无该节点的机型上挂件静默降级（列为 `-`）
- 32 个 hostpol 槽位由 `luci-app-rtl9617c-qos-v2` 与本挂件共享，设备数超过 32 台时后接入的设备不会有速率数据

## IPv6 列开关

「系统 → 系统 → 语言和界面」里的开关名为 **「在状态页隐藏 IPv6 地址」**（`luci.main.hide_client_ipv6`）。

采用「隐藏」而不是「显示」语义的原因：LuCI 的 `form.Flag` 在**取消勾选**时会把选项当作空值
从配置里删除（`rmempty` 行为），若用「显示」语义，取消勾选后配置项消失、读不到值，
就无法与「从未设置过」区分。反过来用「隐藏」语义即可：

| 操作 | 配置状态 | 效果 |
|---|---|---|
| 从未设置 | 选项不存在 | 显示 IPv6（默认） |
| 勾选「隐藏」 | `hide_client_ipv6='1'` | 隐藏 |
| 取消「隐藏」 | 选项被删除 | 显示 |

## License

GPL-2.0-or-later
