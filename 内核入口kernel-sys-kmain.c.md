<br>  _kernel/boot/bootgrub.asm_ //GRUB => GRand Unified Bootloader
<br>  3 extern  kmain 
<br>  4 
<br>  5 global  _start
<br>  6 
<br>  7 _start:
<br>  8     jmp     start
<br>  9 
<br> 10 align   4
<br> 11 
<br> 12 multiboot_header:
<br> 13     dd  0x1BADB002 //MBOOT_MAGIC
<br> 14     dd  0x00000003 //MBOOT_FLAGS
<br> 15     dd  -0x1BADB005 //MBOOT_CHECKSUM = -(MBOOT_MAGIC + MBOOT_FLAGS)
<br> 16 
<br> 17 start:
<br> 18     call    kmain

<br>_kernel/sys/kmain.c_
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
