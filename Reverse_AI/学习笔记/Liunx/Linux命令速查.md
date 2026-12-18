# Linux 命令速查（入门版）

> 适用：12/16–12/17 的 Linux 入门练习  
> 用法：不用背下所有选项。**先按“我想做什么”找到命令，再照着例子敲一遍。**

## 0. 开始前先记住

- 命令格式：`命令 [选项] [参数]`，例如 `ls -lh ~/cs12`
- 四个路径符号：

| 写法   | 含义          |
| ---- | ----------- |
| `/`  | 根目录，所有目录的起点 |
| `~`  | 当前用户的家目录    |
| `.`  | 当前目录        |
| `..` | 上一级目录       |

- 实用按键：`Tab` 补全路径或命令；按两次 `Tab` 查看候选；`↑` 调出上一条命令；`Ctrl+C` 取消当前命令。
- 忘了怎么用：`命令 --help`；想找命令在哪：`which 命令`。
- 每打开一个新终端，先 `pwd` 看清自己在哪，再 `ls` 看清周围有什么。

---

## 1. 找位置、看目录、切目录

| 我想做什么   | 命令               | 例子 / 说明           |
| ------- | ---------------- | ----------------- |
| 我在哪个目录  | `pwd`            | 输出当前目录的绝对路径       |
| 当前目录有什么 | `ls`             | 只列名字              |
| 看详细信息   | `ls -l`          | 权限、属主、大小、时间、名字    |
| 文件大小更好看 | `ls -lh`         | 用 K、M 显示大小        |
| 显示隐藏文件  | `ls -a`、`ls -la` | 以 `.` 开头的文件默认隐藏   |
| 看目录本身   | `ls -ld 目录名`     | 例如 `ls -ld hello` |
| 进入目录    | `cd 目录`          | `cd ~/cs12/hello` |
| 去上一级    | `cd ..`          | `cd ../..` 去上两级   |
| 回家目录    | `cd ~` 或直接 `cd`  | 两者效果一样            |
| 回上一次的目录 | `cd -`           | 在最近两个目录之间切换       |

> 对比：`ls hello` 看的是 hello **里面**；`ls -ld hello` 看的是 hello **这个目录本身**。

---

## 2. 文件与目录操作

| 我想做什么   | 命令                | 例子                         |
| ------- | ----------------- | -------------------------- |
| 建单层目录   | `mkdir 目录名`       | `mkdir test`               |
| 建多层目录   | `mkdir -p 路径`     | `mkdir -p ~/cs12/hello`    |
| 建空文件    | `touch 文件名`       | `touch a.txt`              |
| 写入一行文字  | `echo "内容" > 文件`  | 会覆盖原内容                     |
| 追加一行文字  | `echo "内容" >> 文件` | 加到文件末尾                     |
| 看文本内容   | `cat 文件`          | `cat note.txt`；加 `-n` 显示行号 |
| 复制文件    | `cp 源 目标`         | `cp note.txt note.bak`     |
| 复制目录    | `cp -r 源目录 目标`    | `cp -r hello hello_bak`    |
| 移动或改名   | `mv 原来 新名字`       | `mv old.txt new.txt`       |
| 删除文件    | `rm 文件`           | 建议先 `ls` 确认                |
| 删除空目录   | `rmdir 目录`        | 只能删空目录，更安全                 |
| 删除目录及内容 | `rm -r 目录`        | 递归删除                       |
| 删除前先问一句 | `rm -i 文件`        | 覆盖前询问也可用 `cp -i`、`mv -i`   |

**`rm` 安全提醒**

- Linux 命令行删除**没有回收站**，删除前用 `pwd`、`ls -la` 确认位置和内容。
- 目录里有东西时，`rm 目录名` 会报 `Is a directory`，需要 `rm -r 目录名`。
- `rm -rf` 强制递归删除且不询问，**练习时不建议用**。
- 不随意执行 `rm -rf /`、`rm -rf ~`、`rm -rf *`；用通配符前先用 `ls` 看会匹配什么。
- 蓝色文件名一般是目录；`ls -l` 每行开头 `d` 是目录，`-` 是普通文件。

---

## 3. 权限：`rwx` 与 `chmod`

`ls -l` 第一列示例：

```text
-rwxr-xr-x
│└┬┘└┬┘└┬┘
│ │  │  └─ 其他用户：r-x
│ │  └──── 同组用户：r-x
│ └─────── 所有者：rwx
└───────── 类型：- 文件，d 目录
```

| 权限 | 对文件 | 对目录 |
|---|---|---|
| `r` 读 | 读取内容 | 列出目录里的名字 |
| `w` 写 | 修改内容 | 在目录里创建、删除、改名 |
| `x` 执行 | 运行程序或脚本 | 进入目录（`cd`） |

数字：`r=4`、`w=2`、`x=1`；`644 = rw-r--r--`，`755 = rwxr-xr-x`，`600 = rw-------`。

| 命令                     | 作用                       |
| ---------------------- | ------------------------ |
| `chmod +x hello.sh`    | 增加执行权限，之后可以 `./hello.sh` |
| `chmod u+x hello.sh`   | 只给所有者增加执行权限              |
| `chmod 644 note.txt`   | 所有者读写，其他人只读              |
| `chmod 755 hello.sh`   | 所有者读写执行，其他人读执行           |
| `chmod 600 secret.txt` | 只有所有者能读写                 |

> `u`=所有者，`g`=同组，`o`=其他人，`a`=所有人。不要习惯性 `chmod 777`，权限过宽不安全。

---

## 4. 重定向与管道

| 符号   | 名字    | 作用               | 例子                      |
| ---- | ----- | ---------------- | ----------------------- |
| `>`  | 输出重定向 | 把屏幕输出写到文件，**覆盖** | `ls -l > list.txt`      |
| `>>` | 追加重定向 | 加到文件末尾，不覆盖       | `echo "hi" >> note.txt` |
| `<`  | 输入重定向 | 从文件读取输入          | `cat < note.txt`        |
| `2>` | 错误重定向 | 把报错信息写进文件        | `ls /不存在 2> error.txt`  |
| `\|` | 管道    | 左边命令的输出交给右边命令处理  | `cat note.txt \| wc -l` |

记住：`>` 会清空原内容后再写；`>>` 是追加。不确定时先用 `echo` 测试。

---

## 5. 文本处理与查找

### grep：按内容搜索

```bash
grep "hello" note.txt        # 找包含 hello 的行
grep -n "hello" note.txt     # 显示行号
grep -i "hello" note.txt     # 忽略大小写
grep -v "hello" note.txt     # 显示不匹配的行
grep -c "hello" note.txt     # 统计匹配行数
grep -rn "hello" ~/cs12      # 递归搜索目录，并显示行号
```

### head / tail：看开头和结尾

```bash
head -n 5 note.txt    # 前 5 行；不写 -n 默认 10 行
tail -n 3 note.txt    # 最后 3 行
tail -f /var/log/syslog   # 持续跟踪日志，Ctrl+C 退出
```

### wc：统计

```bash
wc -l note.txt    # 行数
wc -w note.txt    # 单词数
wc -c note.txt    # 字节数
ls | wc -l        # 统计 ls 输出了多少行
```

### find：按文件名和类型找文件

```bash
find ~/cs12 -name "*.c"              # 找名字以 .c 结尾的文件
find ~/cs12 -type f -name "*.txt"    # 只找普通文件
find ~/cs12 -type d                  # 只找目录
find ~/cs12 -maxdepth 2 -name "*.c"  # 最多向下找两层
```

> 通配符要加引号，例如 `"*.c"`，避免被 shell 提前展开。
>
> **find 找文件，grep 找内容。**

---

## 6. PATH：命令去哪里找

```bash
echo $PATH     # 查看 PATH 的值
which gcc      # 查看 gcc 来自哪个目录
which ls
```

`echo $PATH` 可能输出：

```text
/usr/bin:/bin
```

冒号 `:` 是分隔符，表示两个目录：`/usr/bin` 和 `/bin`。输入命令时，shell 按 PATH 从左到右找同名可执行文件。

```bash
hello       # 只会去 PATH 的目录里找，通常找不到
./hello     # 明确运行“当前目录”下的 hello
```

`.` 表示当前目录，`/` 是路径分隔符。**当前目录默认不在 PATH 里**，所以运行自己写的程序要加 `./`。

---

## 7. 判断文件类型与查看字节

| 命令                  | 作用                  | 例子                            |
| ------------------- | ------------------- | ----------------------------- |
| `file 文件`           | 根据内容判断文件类型，不只看扩展名   | `file hello`                  |
| `strings 文件`        | 提取文件里的可打印字符串        | `strings hello \| head -n 20` |
| `strings -n 8 文件`   | 只显示长度至少 8 的字符串      | `strings -n 8 hello`          |
| `xxd 文件`            | 以十六进制查看字节，右侧显示可打印字符 | `xxd note.txt`                |
| `xxd -l 64 文件`      | 只看前 64 字节           | `xxd -l 64 note.txt`          |
| `xxd -g 1 -l 32 文件` | 每 1 字节一组显示          | `xxd -g 1 -l 32 note.txt`     |
| `hexdump -C 文件`     | 没有 xxd 时的替代方案       | `hexdump -C note.txt \| head` |

`xxd` 输出中，左边是偏移量，中间是十六进制字节，右边是对应的可打印字符。

---

## 8. 记忆口诀

- **找位置看目录切目录**：`pwd`、`ls`、`cd`
- **建目录建文件看文本**：`mkdir`、`touch`、`cat`
- **复制移动删除**：`cp`、`mv`、`rm`；目录操作记得加 `-r`
- **改权限**：`chmod`；`+x` 加执行，`644` 文本，`755` 脚本
- **保存输出接流水线**：`>` 覆盖，`>>` 追加，`|` 传给下一个命令
- **看头看尾数一数**：`head`、`tail`、`wc`
- **找文件用 find，找内容用 grep**
- **PATH 决定命令去哪找**：自己写的程序用 `./hello`
- **认文件三件套**：`file` 看类型，`strings` 看可打印字符串，`xxd` 看十六进制

---

## 9. 常见报错对照

| 报错                          | 常见原因               | 怎么办                           |
| --------------------------- | ------------------ | ----------------------------- |
| `No such file or directory` | 路径写错、文件不存在         | 用 `pwd`、`ls` 检查路径             |
| `Is a directory`            | 对目录用了 `rm`、`cat` 等 | 删除目录用 `rm -r`；查看目录用 `ls`      |
| `Permission denied`         | 没有权限；脚本没有执行位       | 检查 `ls -l`；脚本用 `chmod +x`     |
| `File exists`               | `mkdir` 的目录已存在     | 确认是否已有；需要时可加 `-p`             |
| `command not found`         | 命令拼错，或程序不在 PATH    | 用 `which` 查；运行当前目录程序用 `./程序名` |

---

## 10. 今日练习

```bash
mkdir -p ~/linux_day2
cd ~/linux_day2

printf 'hello linux\nsecond line\n' > note.txt
printf '#!/bin/bash\necho "my script works"\n' > hello.sh

cat note.txt
ls -l
chmod u+x hello.sh
./hello.sh
ls -l hello.sh

ls -l /etc/passwd > list.txt
cat list.txt
grep -n "root" /etc/passwd | head -n 3
wc -l note.txt
find ~/linux_day2 -type f -name "*.txt"

echo $PATH
which gcc
file hello.sh
strings hello.sh
xxd note.txt | head -n 4
```
