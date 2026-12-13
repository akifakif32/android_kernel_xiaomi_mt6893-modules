ifneq ($(wildcard $(KERNEL_SRC)/$(DEVICE_MODULES_REL_DIR)/Makefile.include),)
include $(KERNEL_SRC)/$(DEVICE_MODULES_REL_DIR)/Makefile.include
EXTRA_SYMBOLS += $(wildcard $(abspath $(CURDIR)/../../../../conninfra)/*Module.symvers)
else
EXTRA_SYMBOLS += $(wildcard $(abspath $(CURDIR)/../../../../conninfra)/*Module.symvers)
endif

export AUTOCONF_H=$(O)/include/generated/autoconf.h

KBUILD_OPTIONS += KBUILD_EXTRA_SYMBOLS="$(EXTRA_SYMBOLS)"

all: PRIVATE_SYSMBOLS := $(extra_symbols)
all:
	$(MAKE) -C $(KERNEL_SRC) M=$(CURDIR) modules $(KBUILD_OPTIONS)

modules_install:
	$(MAKE) M=$(CURDIR) -C $(KERNEL_SRC) modules_install

clean:
	$(MAKE) -C $(KERNEL_SRC) M=$(CURDIR) clean
