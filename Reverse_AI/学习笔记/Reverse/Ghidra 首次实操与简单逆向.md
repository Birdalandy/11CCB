# 12-19 Reverse 课堂笔记：Ghidra 首次实操与简单逆向

> 今天分析的是老师编写的授权教学靶子 `check.exe`，只用于练习“输入 → 比较 → 分支”的逆向主线。
> 已实际完成：用 Ghidra 导入程序、自动分析、定位 `main`、阅读 `verify` 反编译。
> 尚未完成：Strings/XRefs 的亲手操作、GDB 动态验证、编写 `Reverse_01.md`。

---

## 1. 今天先纠正的两个概念

### 1.1 ELF 与 PE

| 格式 | 主要系统 | 例子 |
|---|---|---|
| ELF | Linux | 之前的 `md_elf` |
| PE | Windows | 今天的 `check.exe` |

格式要看文件内容，不是只看扩展名。Ghidra 导入时会自动识别格式和架构。

### 1.2 立即数不是地址

- **立即数**：直接写在指令里的常数。例如 `mov eax, 0x2a` 是把十进制的 42 放进 `eax`。
- **地址**：出现在 `call`、`jmp` 的目标、符号引用、`lea` 等地址计算中。

今天在反汇编里对照过：

```asm
mov $0x40, %edx          # 0x40 是常数，十进制 64，不是地址
call 140001760 <verify>  # 140001760 是 verify 的入口地址
```

objdump 的 AT&T 语法里，立即数通常带 `$`；到 Ghidra 的 Intel 风格里没有 `$`，要看指令是在赋值还是在跳转/引用地址。

---

## 2. 今天的靶子

[check.exe](../../cs_day12_19/reverse_lab/check.exe) 是 Windows PE、x86-64 控制台程序，用 `gcc -g -O0` 保留符号编译。源码在 [check.c](../../cs_day12_19/reverse_lab/check.c)，按练习要求先逆向再对照源码。

程序表面上的行为：

```text
提示输入密码 → 读取一行 → 判断 → success 或 fail
```

逆向的目标是回答四个问题：

1. 输入在哪里？
2. 和什么比较？
3. 比较结果如何影响分支？
4. 哪一个输入会走到 `success`？

---

## 3. Ghidra 实操流程

### 3.1 新建工程与导入

1. 启动 `ghidraRun.bat`。
2. `File → New Project… → Non-Shared Project`，建立工程 `reverse_01`。
3. `File → Import File…` 选择 `check.exe`，导入摘要应为 **Portable Executable (PE)**、x86 64 位。
4. 分析选项保持 `Standard Defaults`，点 **Analyze**，等右下角进度结束。

注意：**新建了工程不等于导入了程序**。工程树里出现 `check.exe` 才表示导入成功。

**自动分析不是运行程序。** 它在静态地识别函数、字符串、引用和调用关系；Ghidra 打开程序本身不会执行它。

### 3.2 找到 `main`

- 在左侧 **Symbol Tree → Functions** 里展开并双击 `main`。
- `main` 的地址是 **`0x140001795`**，底部状态栏和右侧 `Decompile: main` 都能确认。
- 在反汇编 `Listing` 与右侧 `Decompiler` 之间可以拖动分隔线，把伪代码窗口拉宽，否则长行会被截断。

若不小心关了窗口或找不到函数：

- `Window → Decompiler` 或 `Window → Listing` 可重新打开对应窗口。
- 布局乱了可用 `Window → Reset Window Layout`。
- 点反汇编窗口后按 `G`，输入 `0x140001795` 可直接跳回 `main`。
- 分不清时看左侧标题：**Program Trees** 是节区树，**Symbol Tree** 才是函数、导入、导入符号所在的树。

### 3.3 `main` 的伪代码骨架

今天在 Decompiler 里看到的关键动作：

```c
printf("Enter password: ");
...
fgets(input, 0x40, ...);
...
verify(input);
```

- 输入读入局部数组 `input[64]`；`0x40` 就是十进制的 64，是传给 `fgets` 的缓冲区大小。
- `fgets` 后面还会处理行尾换行，然后在决定分支前把 `input` 传给 `verify`。
- 顶尖的 `unknown calling convention` 警告以及 `__main`、`__acrt_iob_func` 等是编译器/运行库细节，不妨碍读我们这个程序的校验逻辑。

截图：[Ghidra 定位到 main](../../cs_day12_19/reverse_lab/ghidra_main.png)

---

## 4. 核心比较：`verify` 做了什么

在反编译窗口双击 `verify`，或在 `Symbol Tree → Functions` 里点击它。Ghidra 给出的核心两行是：

```c
int verify(char *input)
{
    int iVar1;
    ...
    iVar1 = strcmp(in_RCX, "R3v_St4rt!");
    return (int)(iVar1 == 0);
}
```

逐项理解：

- `verify` 的函数入口地址是 `0x140001760`，`main` 通过 `CALL verify` 调用它。
- `in_RCX` 对应函数参数 `input`。Windows 64 位调用约定中第一个参数从 `RCX` 传入，Ghidra 因此起了这个名字。
- 第二个参数是内置的字符串常量 `"R3v_St4rt!"`，位于只读数据 `.rdata`。
- **`strcmp` 的返回值不是“相等就是 1”**：两个字符串相等时它返回 **0**，不相等时返回非 0。
- 后面又做了 `iVar1 == 0` 的布尔转换，所以 `verify` 的返回值恰好相反地变成了：

| 输入情况 | `strcmp` 返回 | `iVar1 == 0` 的值 | `verify` 返回（EAX） |
|---|---:|---:|---:|
| 与 `"R3v_St4rt!"` 完全相同 | 0 | 1（真） | **1** |
| 不同 | 非 0 | 0（假） | **0** |

因此正确输入就是：

```text
R3v_St4rt!
```

注意大小写、下划线和末尾的感叹号；`strcmp` 区分大小写。`R3v_St4rt!` 共 10 个字符。

截图：[Ghidra 查看 verify 的 strcmp](../../cs_day12_19/reverse_lab/ghidra_verify.png)

### 对照汇编：布尔值怎么来的

`verify` 的反汇编可以概括为：

```asm
CALL strcmp
TEST EAX, EAX        ; 根据 strcmp 的返回值设置标志
SETE AL              ; EAX == 0 时 AL = 1，否则 AL = 0
MOVZX EAX, AL        ; 把 AL 零扩展进 EAX，作为 verify 的返回值
RET
```

高级语言的 `return strcmp(...) == 0;` 到机器层就是“调用 `strcmp` → 测试结果 → 把零结果转成布尔值 → 返回”。

---

## 5. 返回后怎么选分支

回到 `main`，`CALL verify` 后的汇编是：

```asm
CALL verify
TEST EAX, EAX
JE   140001845       ; EAX == 0 时跳走，去 fail
...                  ; 不跳：顺序执行 success 分支
CALL puts            ; 参数指向 "success"
...
140001845:
CALL puts            ; 参数指向 "fail"
...
```

`TEST EAX, EAX` 相当于检查 `EAX` 是不是 0：结果为 0 时零标志 `ZF = 1`，否则 `ZF = 0`。`JE`（等价于 `JZ`）在 `ZF = 1` 时跳转。

| 输入 | `verify` 返回 EAX | `TEST EAX, EAX` 后 | `JE` 是否跳 | 输出 |
|---|---:|---|---|---|
| `R3v_St4rt!` | 1 | `ZF = 0` | 不跳，顺序执行 | `success` |
| 错误输入 | 0 | `ZF = 1` | 跳到 `140001845` | `fail` |

用高级语言表达就是：

```c
if (verify(input)) {
    puts("success");
} else {
    puts("fail");
}
```

但编译器可以换一种布局：检查为假就跳到 `fail`，成功路径直接顺着往下走。因此**读汇编时要盯住比较的值和标志位，不能只按“跳转就是成功”猜**。这里的关键是：`verify` 已经返回“是否匹配”的布尔值，不再是 `strcmp` 的原始返回值。

---

## 6. 今天得到的逆向结论

- 输入：`main` 的局部数组 `input[64]`，由 `fgets` 读入。
- 校验函数：`verify`，位于 `0x140001760`。
- 比较点：`verify` 内的 `CALL strcmp`，比较用户输入与 `"R3v_St4rt!"`。
- 比较语义：`strcmp` 相等返回 0；`verify` 的 `== 0` 再把它转成 1。
- 成功路径：`main` 中 `CALL verify` → `TEST EAX,EAX` → `JE` 不跳 → `puts("success")`。
- 正确输入：`R3v_St4rt!`。

至此，**只用 Ghidra 静态阅读**已经能从输入追到比较再到成功分支。

---

## 7. 还没做完的部分

- **Strings + XRefs**：在 `Window → Defined Strings` 里找 `success`/`fail`，查看引用，再从使用字符串的 `LEA`/`PUSH`、`CALL puts` 附近反推成功分支。今天读 `verify` 时直接看到了常量，但这套反向追踪还需要亲手做一遍。
- **动态验证**：用 GDB 在 `verify` 或 `main` 的 `TEST EAX,EAX` 处下断点，输入错误值和正确值，检查 `EAX`、零标志与跳转是否与静态分析一致。这一步还没有做。
- **归档报告**：整理成 `Reverse_01.md`，包含输入、比较点、分支、正确输入、调试记录。

---

## 8. 合上笔记自测

1. `verify` 返回 1 代表输入正确还是错误？它和 `strcmp` 的返回值是什么关系？
2. 输入正确时为什么 `JE` 不跳？`ZF` 此时是几？
3. `TEST EAX, EAX` 和 `JE` 各负责什么？
4. 如果 `main` 里只看到 `CALL verify` 而没有 `CMP` 指令，还能判断分支吗？依据是什么？
5. 为什么 Ghidra 自动分析结束时程序并没有被运行？
