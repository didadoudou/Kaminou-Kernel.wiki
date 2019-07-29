<br>void kmain(void)
<br>23 {
<br>... 
<br>28   kGDT_init();
<br>29   kIDT_init();
<br>30   kPIC_init();
<br>31   kMM_init();
<br>32   initEsp();
<br>33 
<br>34   sti();
<br>...
<br>}
