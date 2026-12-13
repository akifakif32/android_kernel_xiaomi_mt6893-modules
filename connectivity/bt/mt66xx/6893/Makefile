# SPDX-License-Identifier: GPL-2.0

include $(wildcard $(KERNEL_SRC)/$(DEVICE_MODULES_REL_DIR)/Makefile.include)

EXTRA_SYMBOLS += $(wildcard $(abspath $(CURDIR)/../../../conninfra)/*Module.symvers)
EXTRA_SYMBOLS += $(wildcard $(abspath $(CURDIR)/../../../connfem)/*Module.symvers)

modules modules_install clean:
	$(MAKE) -C $(KERNEL_SRC) M=$(CURDIR) $(KBUILD_OPTIONS) KBUILD_EXTRA_SYMBOLS="$(EXTRA_SYMBOLS)" $(@)
