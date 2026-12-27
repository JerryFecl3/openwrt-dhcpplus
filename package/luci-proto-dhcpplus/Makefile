include $(TOPDIR)/rules.mk

PKG_NAME:=luci-proto-dhcpplus
include ../version.mk
PKG_LICENSE:=MIT

include $(INCLUDE_DIR)/package.mk

define Package/luci-proto-dhcpplus
  SECTION:=luci
  PKGARCH:=all
  CATEGORY:=LuCI
  SUBMENU:=6. Protocols
  TITLE:=LuCI support for DHCP+ automatic authentication
  DEPENDS:=+luci-base
  EXTRA_DEPENDS:=netifd-proto-dhcpplus (=$(PKG_VERSION)-r$(PKG_RELEASE))
endef

define Build/Compile
endef

define Package/luci-proto-dhcpplus/install
	$(INSTALL_DIR) $(1)/www/luci-static/resources/protocol
	$(INSTALL_DATA) ./htdocs/luci-static/resources/protocol/dhcpplus.js $(1)/www/luci-static/resources/protocol/dhcpplus.js
endef

$(eval $(call BuildPackage,luci-proto-dhcpplus))
