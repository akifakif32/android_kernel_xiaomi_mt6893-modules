modules modules_install clean:
	$(MAKE) -C $(KERNEL_SRC) M=$(CURDIR) $(KBUILD_OPTIONS) KBUILD_EXTRA_SYMBOLS="$(EXTRA_SYMBOLS)" $(@)
