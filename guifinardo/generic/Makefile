include $(TOPDIR)/rules.mk

PROFILE_DESCRIPTION:=Xarxa Guifinardo

PKG_CONFIGS:=\
	CONFIG_CLEAN_IPKG=y

PKG_CONFLICTS:=\
	-dnsmasq \
	-odhcpd-ipv6only

PROFILE_DEPENDS:=\
	+profile-libremesh-suggested-packages

include ../../_hacks/index.mk
include ../../profile.mk
