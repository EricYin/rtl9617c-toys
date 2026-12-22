include $(TOPDIR)/rules.mk

LUCI_TITLE:=Realtek Taurus (RTL9617C/9615C/9607DM) Hardware-Accelerated PON L2 Bridge Assistant
LUCI_DESCRIPTION:=Lightweight, standalone LuCI plugin for configuring \
  hardware-offloaded PON (EPON/GPON/XG-PON) to LAN L2 bridging on Realtek \
  Taurus (RTL9617C/9615C/9607DM) ONUs without needing the full Multi-WAN suite. Automatically manages \
  vlan_filtering=0 bridges, single-line tagged multiplexing, firewall4 \
  hardware flowtable zone bindings (required by rtl_fe_port_ready), \
  IPTV hardware multicast (mcast_hw=1), LAN lockout protection, snapshot \
  rollback, and live L3FE bridge flow diagnostics.
LUCI_DEPENDS:=@(TARGET_taurus||TARGET_rtl9617c) +luci-base +rpcd-mod-ucode \
  +ucode-mod-fs +ucode-mod-uci +ucode-mod-ubus
LUCI_PKGARCH:=all
PKG_VERSION:=1.0.0
PKG_RELEASE:=2
PKG_LICENSE:=GPL-2.0-or-later

define Package/luci-app-rtl9617c-pon-bridge/postinst
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] || {
	rm -f /tmp/luci-indexcache.*
	rm -rf /tmp/luci-modulecache/
	/etc/init.d/rpcd reload 2>/dev/null
	/etc/init.d/rtl9617c-pon-bridge enable 2>/dev/null || true
}
exit 0
endef

define Package/luci-app-rtl9617c-pon-bridge/postrm
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] || {
	rm -f /tmp/luci-indexcache.*
	rm -rf /tmp/luci-modulecache/
	/etc/init.d/rpcd reload 2>/dev/null
}
exit 0
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
