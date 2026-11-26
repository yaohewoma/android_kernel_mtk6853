#
# Copyright (C) 2015 MediaTek Inc.
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License version 2 as
# published by the Free Software Foundation.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
# GNU General Public License for more details.
#

#
# Makefile for misc devices that really don't fit anywhere else.
#
MTK_PLATFORM := $(subst ",,$(CONFIG_MTK_PLATFORM))
# PERM00 (OPPO K7x) device config uses ARCH_MTK_PROJECT=oppo6853; this project dir
# is named k6853v1_64_6360 in this tree. Redirect so the sensors resolve.
ifeq ($(strip $(ARCH_MTK_PROJECT)),oppo6853)
IMGSENSOR_PROJECT_DIR := k6853v1_64_6360
else
IMGSENSOR_PROJECT_DIR := $(ARCH_MTK_PROJECT)
endif
ARCH_MTK_PROJECT_UNUSED := $(subst ",,$(CONFIG_ARCH_MTK_PROJECT))
IMGSENSOR_DRIVER_PATH  := $(srctree)/drivers/misc/mediatek/imgsensor/src

define FILTER_PROJECT_DRV
ifneq ($(wildcard $(IMGSENSOR_DRIVER_PATH)/$(MTK_PLATFORM)/camera_project/$(IMGSENSOR_PROJECT_DIR)/$(1)),)
project_drv += $(1)/
endif
endef



ifneq ($(wildcard $(IMGSENSOR_DRIVER_PATH)/$(MTK_PLATFORM)/camera_project/$(IMGSENSOR_PROJECT_DIR)/camera_hw),)
obj-y				+= camera_hw/
endif

$(foreach drv,$(subst $\",,$(CONFIG_CUSTOM_KERNEL_IMGSENSOR)),$(eval $(call FILTER_PROJECT_DRV,$(drv))))

obj-y += $(project_drv)

ifneq ($(project_drv),)
$(info imgsensor drv by project $(project_drv))
endif
