# RTL9617C Toys 插件开发指南 / Plugin Guide

本指南给出符合 `rtl9617c-toys` 规范的最小样板，确保挂件同时兼容 **OpenWrt** 与 **ImmortalWrt**、支持 `apk`/`opkg` 热装热卸、且不随上游 LuCI 升级损坏。

---

## 1. 推荐目录布局

```text
luci-app-rtl9617c-<name>/
├── Makefile
├── htdocs/
│   └── luci-static/resources/view/status/include/
│       └── 41_rtl9617c_<name>.js     # 独立文件，严禁覆盖 10_system.js / 40_dhcp.js
├── root/
│   └── usr/share/rpcd/
│       ├── acl.d/
│       │   └── luci-mod-status-rtl9617c-<name>.json  # 独立增量 ACL
│       └── ucode/
│           └── luci.rtl9617c-<name>  # 进程内 ucode RPC，避免 shell CGI fork
└── po/
    └── zh_Hans/
        └── rtl9617c-<name>.po        # 可选中文翻译
```

---

## 2. 无侵入扩展 LuCI「状态 → 总览」已有卡片（单例装饰模式）

LuCI 的 `L.require()` 对每个模块只实例化一次并缓存单例；`status/index.js` 对 `render()` 返回 `null` 的 include 容器保持 `display: none`。

因此可以通过独立文件 `41_rtl9617c_<name>.js` 在运行期安全包装 `10_system` 或 `40_dhcp`（参考 [`luci-app-rtl9617c-pon/status-temp/htdocs/.../11_rtl9617c_temp.js`](https://github.com/crysister/luci-app-rtl9617c-pon/blob/main/status-temp/htdocs/luci-static/resources/view/status/include/11_rtl9617c_temp.js)）：

```js
// SPDX-License-Identifier: GPL-2.0-or-later
'use strict';
'require baseclass';
'require rpc';
'require view.status.include.40_dhcp as dhcpInclude';

var callStats = rpc.declare({
	object: 'luci.rtl9617c-example',
	method: 'stats',
	expect: { '': {} }
});

if (dhcpInclude && !dhcpInclude.__rtl9617cWrapped &&
	typeof(dhcpInclude.load) === 'function' &&
	typeof(dhcpInclude.render) === 'function') {
	var origLoad = dhcpInclude.load;
	var origRender = dhcpInclude.render;
	dhcpInclude.__rtl9617cWrapped = true;

	dhcpInclude.load = function() {
		return Promise.all([
			origLoad.call(this),
			L.resolveDefault(callStats(), {})
		]).then(function(res) {
			return { __wrapped: true, orig: res[0], extra: res[1] };
		});
	};

	dhcpInclude.render = function(data) {
		var origData = (data && data.__wrapped) ? data.orig : data;
		var extra = (data && data.__wrapped) ? data.extra : {};
		var node = origRender.call(this, origData);
		// 在此处安全增强 node DOM（如追加列/单元），切勿假定上游 Promise.all 长度
		return node;
	};
}

return baseclass.extend({
	title: '',
	render: function() { return null; }
});
```

---

## 3. 独立增量 rpcd ACL（不改 `luci-mod-status-index.json`）

`rpcd` 启动时会扫描 `/usr/share/rpcd/acl.d/*.json` 并按顶层组名增量叠加授权，因此只需放一个独立文件：

```json
{
	"luci-mod-status-index": {
		"description": "Grant read access to luci.rtl9617c-example on status overview",
		"read": {
			"ubus": {
				"luci.rtl9617c-example": [ "stats" ]
			}
		}
	}
}
```

---

## 4. 读取 `hostpol` 硬件计数器的最佳实践

- 硬件路径：`/sys/kernel/debug/rtl9617c_te/hostpol`（`RTL_TE_HOSTPOL_ENTRIES = 32` 槽位）；
- 触发锁存：优先单次写入 **`mib all`**（自 `rtl9617c-immortalwrt@2f75670452` 起支持，无 `printk` 阻塞）；若返回 `-EINVAL`（老内核）再回退逐条 `mib <idx>`；
- 计算速率：必须用单调递增的累计字节 `rx`（上行）/ `tx`（下行）按 `(cur - prev) / dt` 差分计算，不要依赖会被其他轮询方清零的 `last_delta`；
- 槽位共存：`luci-app-rtl9617c-qos-v2` 也会管理 `hostpol` 槽位；自动追踪未限速设备（`add <mac> 0 0`）时需注意 32 槽上限与优雅降级，避免覆盖 `qos-v2` 的限速配置。

---

## 5. `Makefile` 缓存刷新钩子

确保包内 `postinst` 和 `postrm` 均清理 LuCI 缓存并重载 `rpcd`：

```makefile
define Package/luci-app-rtl9617c-example/postinst
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] || {
	rm -f /tmp/luci-indexcache.*
	rm -rf /tmp/luci-modulecache/
	/etc/init.d/rpcd reload 2>/dev/null
}
exit 0
endef

define Package/luci-app-rtl9617c-example/postrm
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] || {
	rm -f /tmp/luci-indexcache.*
	rm -rf /tmp/luci-modulecache/
	/etc/init.d/rpcd reload 2>/dev/null
}
exit 0
endef
```
