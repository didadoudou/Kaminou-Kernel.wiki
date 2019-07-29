<br>void kmain(void)
<br>23 {
`... `
`28   kGDT_init();`
`29   kIDT_init();`
`30   kPIC_init();`
`31   kMM_init();`
`32   initEsp();`
`33 `
`34   sti();`
`...`
`}`
