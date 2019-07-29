<br>void kmain(void)
<br>23 {
<br>... 
<br>28   kGDT_init();  //GDT
<br>29   kIDT_init();  //IDT
<br>30   kPIC_init();  //可编程中断控制器
<br>31   kMM_init();   //内存
<br>32   initEsp();    //内核栈地址
<br>33 
<br>34   sti();        //允许中断
<br>...
<br>}
