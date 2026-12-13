# SPDX-License-Identifier: BSD-2-Clause
KVERSION := $(shell uname -r)

GEN4M_PATH := $(abspath $(dir $(lastword $(MAKEFILE_LIST))))
CONN_ALPS_OUT_PATH := $(abspath $(GEN4M_PATH)/../../..)
CONNECTIVITY_OUT_PATH := $(if $(CONN_ALPS_OUT_PATH), $(CONN_ALPS_OUT_PATH), $(CONN_EAP_OUT_PATH))

$(info Default out path=$(CONN_ALPS_OUT_PATH))
$(info Connectivity out path=$(CONNECTIVITY_OUT_PATH))

ifneq ($(CONNECTIVITY_OUT_PATH),)
	SEGMENT := SP
	KERNEL_DIR=$(KERNEL_SRC)
	MODULE_PWD=$(M)/../..
	include $(KERNEL_SRC)/$(DEVICE_MODULES_REL_DIR)/Makefile.include
ifneq ($(_CONNAC_VER), 1_0)
	EXTRA_SYMBOLS += $(wildcard $(abspath $(CONNECTIVITY_OUT_PATH)/conninfra/*Module.symvers))
	EXTRA_SYMBOLS += $(wildcard $(abspath $(CONNECTIVITY_OUT_PATH)/connfem/*Module.symvers))
	EXTRA_SYMBOLS += $(wildcard $(abspath $(CONNECTIVITY_OUT_PATH)/wlan/adaptor/wlan_page_pool/*Module.symvers))
endif
ifeq ($(_CONNAC_VER), 1_0)
	EXTRA_SYMBOLS += $(wildcard $(abspath $(CONNECTIVITY_OUT_PATH)/common/*Module.symvers))
	EXTRA_SYMBOLS += $(wildcard $(abspath $(CONNECTIVITY_OUT_PATH)/wlan/adaptor/build/connac1x/*Module.symvers))
else
	EXTRA_SYMBOLS += $(wildcard $(abspath $(CONNECTIVITY_OUT_PATH)/wlan/adaptor/build/connac3x/*Module.symvers))
	EXTRA_SYMBOLS += $(wildcard $(abspath $(CONNECTIVITY_OUT_PATH)/wlan/adaptor/build/connac2x/*Module.symvers))
endif

else
	KERNEL_DIR=/lib/modules/$(shell uname -r)/build
	MODULE_PWD=$(PWD)
	EXTRA_SYMBOLS := $(wildcard $(MODULE_PWD)/../conninfra/*Module.symvers)
	EXTRA_SYMBOLS += $(wildcard $(MODULE_PWD)/../adaptor/wlan_page_pool/*Module.symvers)
	EXTRA_SYMBOLS += $(wildcard $(MODULE_PWD)/../connfem/*Module.symvers)
endif
MODULE_PWD := $(GEN4M_PATH)
$(info gen4m depends on following symbols:[${EXTRA_SYMBOLS}])
modules modules_install clean:
	$(MAKE) -C $(KERNEL_DIR) M=$(MODULE_PWD) $(KBUILD_OPTIONS) EXTRA_CFLAGS="$(EXTRA_CFLAGS)" KBUILD_EXTRA_SYMBOLS="$(EXTRA_SYMBOLS)" MODULE_NAME=$(_MODULE_NAME) SEGMENT=$(SEGMENT) $(@)
