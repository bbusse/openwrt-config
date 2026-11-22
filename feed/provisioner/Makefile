include $(TOPDIR)/rules.mk

PKG_NAME:=provisioner
PKG_SOURCE_DATE:=2026-11-22
PKG_SOURCE_VERSION:=27296097ddb2161bf3d6967d2f3b9b22803feb1c
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/bbusse/provisioner.git
PKG_MIRROR_HASH:=skip

PKG_BUILD_DEPENDS:=golang/host
PKG_BUILD_PARALLEL:=1
PKG_BUILD_FLAGS:=no-mips16

GO_PKG:=github.com/bbusse/provisioner
GO_PKG_BUILD_PKG:=$(GO_PKG)/cmd/provisioner
GO_PKG_INSTALL_BIN_PATH:=/usr/sbin

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-package.mk

define Package/provisioner
  SECTION:=net
  CATEGORY:=Network
  TITLE:=First-boot provisioning endpoint and client
  URL:=https://github.com/bbusse/provisioner
  DEPENDS:=$(GO_ARCH_DEPENDS)
endef

define Package/provisioner/description
  provisioner serves sealed device files to devices that authenticate with
  a client certificate (provisioner router) and keeps a router's provisioning
  files in sync with their repository (provisioner fetch-profiles). The
  services come from fetch-profiles and the provisioning repository
endef

$(eval $(call GoBinPackage,provisioner))
$(eval $(call BuildPackage,provisioner))
