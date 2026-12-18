### Linux ELF 工具笔记

- 程序：md_elf，由 gcc -g -O0 -Wall -Wextra md.c -o md_elf 编译
- ELF 类型：ELF64，小端，x86-64，DYN（PIE 可执行文件）
- 入口地址：0x1050（指向 .text 开头，通常为启动代码，不是 main）
- main：地址 0x1139，大小 36 字节，位于 .text

## 节区
- .text   地址 0x1050，大小 0x10d，AX：程序指令
- .rodata 地址 0x2000，大小 0xe，A：只读常量、格式字符串
- .data   大小 0x10，WA：已初始化的全局/静态变量
- .bss    NOBITS，大小 8，WA：未初始化全局/静态变量，不占文件空间
- .symtab 符号表，不加载进内存

## 工具结论
- readelf -h：看架构、类型、入口地址
- readelf -S：看节区
- readelf -s：看符号表；main 为 FUNC、GLOBAL、已定义
- nm：T main 表示本程序定义的函数；U printf 表示外部导入
- objdump -d：main 中 call 1030 <printf@plt>，ret 返回
- ldd：依赖 libc.so.6（提供 printf）和 ld-linux-x86-64.so.