include $(TOPDIR)/rules.mk

PKG_NAME:=mdns-discover
PKG_SOURCE_DATE:=2026-10-18
PKG_SOURCE_VERSION:=79f912d4c0cab694e25721b40a2a3ba9ae2f31e4
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/bbusse/mdns-discover.git
PKG_MIRROR_HASH:=skip

PKG_LICENSE:=BSD-3-Clause
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=golang/host
PKG_BUILD_PARALLEL:=1
PKG_BUILD_FLAGS:=no-mips16

GO_PKG:=github.com/bbusse/mdns-discover
GO_PKG_BUILD_PKG:=$(GO_PKG)

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-package.mk

define Package/mdns-discover
  SECTION:=net
  CATEGORY:=Network
  TITLE:=mDNS service discovery and relay
  URL:=https://github.com/bbusse/mdns-discover
  DEPENDS:=$(GO_ARCH_DEPENDS)
endef

define Package/mdns-discover/description
  mdns-discover lists mDNS services. Its relay joins two links that
  multicast cannot cross, e.g. over a WireGuard tunnel. The mdns-relay
  service runs it once a peer is set in /etc/config/mdns-relay
endef

define Package/mdns-discover/conffiles
/etc/config/mdns-relay
endef

define Package/mdns-discover/install
	$(call GoPackage/Package/Install/Bin,$(1))
	$(INSTALL_DIR) $(1)/etc/init.d $(1)/etc/config
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/contrib/openwrt/mdns-relay $(1)/etc/init.d/mdns-relay
	$(INSTALL_CONF) $(PKG_BUILD_DIR)/contrib/openwrt/mdns-relay.config $(1)/etc/config/mdns-relay
endef

$(eval $(call GoBinPackage,mdns-discover))
$(eval $(call BuildPackage,mdns-discover))
