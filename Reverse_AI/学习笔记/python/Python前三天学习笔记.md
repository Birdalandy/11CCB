# Python 前三天学习笔记

> 日期：2026-12-16 ～ 2026-12-18
> 背景：已有 C 语言基础；学 Python 是为了后续写逆向/Misc 的辅助脚本。
> 范围：只整理这三天真正学过的内容，`struct`、异常处理还没开始。


---
## 1. 从 C 到 Python：语法对照

| C                         | Python                       |       |                  |
| ------------------------- | ---------------------------- | ----- | ---------------- |
| `int x = 3;`              | `x = 3`（不用声明类型）              |       |                  |
| `if (x > 0) { ... }`      | `if x > 0:` 下面缩进 4 个空格       |       |                  |
| `for (i = 0; i < n; i++)` | `for i in range(n):`         |       |                  |
| `int a[] = {1, 2};`       | `nums = [1, 2]`              |       |                  |
| `printf("%d", x);`        | `print(x)` 或 `print(f"{x}")` |       |                  |
| `&&`、`                    |                              | `、`!` | `and`、`or`、`not` |
| `true` / `false`          | `True` / `False`             |       |                  |
| `x / y`（整数会截断）            | `x / y` 得小数；`x // y` 才是整除    |       |                  |
| 结构体/映射                    | 字典 `d = {}`，`d[key] = value` |       |                  |

要点：

- 代码块用**冒号和缩进**表示，没有 `{}`。
- Python **不需要写分号**。
- 没有 `i++`，用 `i += 1`。
- 变量没有固定类型，同一个名字可以重新绑定成别的类型。

---

## 2. 变量、类型与运算

```python
age = 18          # int
price = 9.9       # float
name = "小明"     # str
passed = True     # bool
nothing = None    # 空值，类似 NULL

print(type(age))  # <class 'int'>
```

- 常用类型转换：`int("18")`、`float("9.5")`、`str(18)`。
- 算术：`+ - * / // % **`。
- 比较：`== != > < >= <=`，结果是 `bool`。
- 判断相等用 `==`；`=` 是赋值。
- 逻辑运算：`and`、`or`、`not`。

```python
print(9 / 5)    # 1.8，普通除法得到小数
print(9 // 5)   # 1，整除
print(9 % 5)    # 4，取余
print(2 ** 3)   # 8，乘方
```

**不要拿内置函数名当变量名：** `sum`、`max`、`min`、`len`、`list`、`str`、`dict` 等。例如把 `sum` 赋成整数后再写 `sum(nums)`，会报 `TypeError: 'int' object is not callable`。

---

## 3. 条件与循环

```python
score = 72

if score >= 90:
    print("优秀")
elif score >= 60:
    print("及格")
else:
    print("不及格")
```

- 多分支用 `elif`，不是 `else if`。
- 行尾冒号不能少。
- 被重复执行的代码块必须缩进。

**遍历列表：**

```python
nums = [3, 8, 5, 11, 7]
total = 0

for x in nums:
    total += x
```

**`range(起点, 终点, 步长)`：** 产生整数序列，终点不包含，常配合 `for` 使用。

```python
range(5)          # 0, 1, 2, 3, 4
range(2, 6)       # 2, 3, 4, 5
range(0, 20, 16)  # 0, 16
range(0, 40, 16)  # 0, 16, 32
list(range(0, 40, 16))  # [0, 16, 32]
```

需要下标时，用 `for i in range(len(nums)):`；只需要元素时优先 `for x in nums:`。

**`while`：**

```python
i = 0
while i < 3:
    print(i)
    i += 1
```

`break`、`continue` 与 C 用法相近。`continue` 表示跳过本轮剩余代码，直接进入下一轮。

---

## 4. 函数

```python
def add(a, b):
    return a + b

result = add(2, 3)
print(result)   # 5
```

- `def 函数名(参数):` 开头，冒号不能少。
- `return` 返回结果；没有 `return` 时函数返回 `None`。
- 函数内的局部变量在函数外看不到。
- 列表作为参数传进函数时，函数内对列表的修改会影响外部（类似传指针）；需要新列表时自己新建并返回。
- `limit=64` 这种写法是默认参数：调用时不传就用 64，传了就按传入值。

```python
def add(a, b=10):
    return a + b

print(add(2))     # 12
print(add(2, 3))  # 5
```

---

## 5. 列表 `list` 与字典 `dict`

### 列表：有序、可变

```python
nums = [3, 8, 5, 11, 7]

print(nums[0])      # 3，下标从 0 开始
print(nums[-1])     # 7，负下标从末尾数
print(len(nums))    # 5
nums.append(13)     # 末尾追加
nums[1] = 80        # 修改下标 1
```

**别名陷阱：**

```python
a = [1, 2]
b = a          # b 和 a 指向同一个列表，不是复制
b.append(3)
print(a)       # [1, 2, 3]

c = a.copy()   # 要新列表就用 copy
```

**手动求最大值/最小值时：** 用首元素初始化，不要写死 `100`、`-1` 这类初值；空列表要另行判断。

```python
largest = nums[0]
smallest = nums[0]
```

内置函数可以直接处理列表：`sum(nums)`、`max(nums)`、`min(nums)`、`len(nums)`。

### 字典：键值对

```python
ages = {"Alice": 18, "Bob": 20}
ages["Cara"] = 19          # 新增 / 修改
print(ages["Alice"])       # 18
print(ages.get("Dan", 0))  # 0，键不存在时返回默认值；直接 ages["Dan"] 会 KeyError

print("Bob" in ages)       # True

for name, age in ages.items():
    print(name, age)
```

**统计出现次数：**

```python
counts = {}
for ch in "banana":
    counts[ch] = counts.get(ch, 0) + 1

print(counts)   # {'b': 1, 'a': 3, 'n': 2}
```

含义：取出 `ch` 的当前计数，没有就当 0，然后加 1 存回去。

### 从键盘读入整数列表

```python
n = list(map(int, input("输入若干整数，空格分隔: ").split()))
```

拆开看：`input()` 返回字符串 → `.split()` 按空白切成字符串列表 → `map(int, ...)` 逐个转换为整数的迭代器 → `list(...)` 收集成真正的整数列表。前面的 `n = []` 是多余的，下一行会直接赋新列表。

---

## 6. `str` 与 `bytes`

- `str`：文本，Unicode 字符序列，如 `"A中"`。
- `bytes`：原始字节序列，每个元素是 0～255 的整数，如 `b"AB"`。

```python
s = "AB"
b = b"AB"

print(s[0])    # 'A'，str
print(b[0])    # 65，int
print(b[0:1])  # b'A'，bytes 切片仍返回 bytes
```

- `bytes` 迭代/取下标得到的是**整数**，不是字符。
- `bytes` 不可修改；要原地修改用 `bytearray`。
- `b"..."` 里只能直接写 ASCII，`b"中"` 会报错，中文要先编码。
- 打印 bytes 时的 `b'...'` 只是显示格式；**`b` 前缀和引号不属于数据，不算长度**：`len(b"hello") == 5`。
- 打印 bytes 时出现的 `\xe4`、`\xb8` 等，是非 ASCII 字节的转义显示，每个转义代表一个字节。

---

## 7. `encode` / `decode` 与 UTF-8

- `str.encode("utf-8")`：文本 → bytes（编码）。
- `bytes.decode("utf-8")`：bytes → 文本（解码）。

```python
text = "A中"
data = text.encode("utf-8")

print(len(text))        # 2，两个字符
print(len(data))        # 4，四个字节
print(data)             # b'A\xe4\xb8\xad'
print(data.hex())       # 41e4b8ad
print(data.decode("utf-8"))        # A中
print(data.decode("utf-8") == text)  # True
```

UTF-8 是变长编码：ASCII 字符 `A` 占 1 字节（`41`），汉字 `中` 通常占 3 字节（`E4 B8 AD`），所以字符数不一定等于字节数。

```python
print(data[1])          # 228，即 0xE4
print(data[1:4])        # b'\xe4\xb8\xad'
print(data[1:4].decode("utf-8"))   # 中
```

注意：

- 编码和解码要用同一种规则，都用 `"utf-8"`。
- 不是所有字节都能解码成文本，随机二进制调用 `decode()` 可能报 `UnicodeDecodeError`；处理未知文件时不要强行 `decode()`。
- `str(data)` 不会把 bytes 还原为文本，只会得到类似 `"b'A\\xe4...'"` 的表示；要用 `.decode("utf-8")`。
- 同一段文本用不同编码会得到不同字节，例如 `"中".encode("gbk").hex()` 是 `d6d0`，不是 UTF-8 的 `e4b8ad`。

---

## 8. 十六进制视图与格式化

一个字节用两位十六进制正好表示 `00`～`FF`。十六进制只是查看方式，不是加密。

```python
data = "A中".encode("utf-8")

print(data.hex())                      # '41e4b8ad'，连续小写 str
print(len(data.hex()))                 # 8 个字符，对应 4 个字节
print(bytes.fromhex("41 e4 b8 ad"))    # b'A\xe4\xb8\xad'，fromhex 可带空格
```

常用转换：

```python
hex(255)             # '0xff'，小写、带前缀、不补零
f"{255:02X}"         # 'FF'，固定两位大写
f"{10:02X}"          # '0A'，不足两位补 0
f"{5:02x}"           # '05'，小写用 x
int("FF", 16)        # 255
int("1A", 16)        # 26
```

- `x` 小写、`X` 大写；`02` 表示宽度 2、不足补零。
- 十六进制数字：`A=10, B=11, C=12, D=13, E=14, F=15`。所以十进制 15 是 `0F`，14 是 `0E`。
- `bytes.hex()` 返回 `str`，没有 `b` 前缀；`hex(255)` 与 `b.hex()` 是不同工具，不要混。

**列表推导式：**

```python
hex_bytes = [f"{b:02X}" for b in chunk]
```

等价于：

```python
hex_bytes = []
for b in chunk:
    hex_bytes.append(f"{b:02X}")
```

- 它返回一个 `list`；每个元素是 `str`。例如 `chunk = b"AB"` 时，`hex_bytes == ['41', '42']`。
- 例如 `[f"{b:02X}" for b in [0, 1, 15, 16]]` 的结果是 `['00', '01', '0F', '10']`。
- 这一行只生成列表，不打印也不拼接。

**`join`：**

```python
" ".join(["41", "42", "0A"])   # '41 42 0A'
"-".join(["41", "42", "0A"])   # '41-42-0A'
```

用前面的字符串作为分隔符，把字符串列表连接成一个 `str`；列表元素必须是字符串，不能是整数。

**切片 `data[起点:终点:步长]`：**

- 包含起点，不包含终点。
- 省略起点默认从 0；`data[:64]` 取前 64 字节。
- 切片越界不报错；文件只有 10 字节时 `data[:64]` 返回全部 10 字节。
- 但下标访问 `data[64]` 越界会报 `IndexError`。
- 切片 `bytes` 返回 `bytes`；切片也适用于 `str` 和 `list`。

```python
raw = b"0123456789"
print(raw[:4])   # b'0123'
print(raw[4:8])  # b'4567'
```

---

## 9. `hexdump.py` 的整体流程

```python
def hexdump(data, limit=64):
    print(f"字节数: {len(data)}")

    head = data[:limit]
    for offset in range(0, len(head), 16):
        chunk = head[offset:offset + 16]
        hex_bytes = [f"{b:02X}" for b in chunk]
        print(f"{offset:08X}  {' '.join(hex_bytes)}")
```

输入、处理和输出：

1. **输入**：命令行给出一个文件路径，用 `open(路径, "rb")` 以二进制方式读出 `bytes`。`with ... as f:` 会在用完后自动关闭文件。
2. **取总数**：`len(data)` 是文件总字节数。
3. **取前 64 字节**：`head = data[:64]`；文件不足 64 字节时就取全部。
4. **每 16 字节一块**：`range(0, len(head), 16)` 产生每行的起始下标 `offset`；`head[offset:offset + 16]` 切出这一行的 `chunk`。
5. **格式化**：遍历 `chunk` 的每个字节整数 `b`，用 `f"{b:02X}"` 变成两位大写十六进制字符串，得到列表 `hex_bytes`。
6. **输出一行**：`{offset:08X}` 把该行起始位置显示成 8 位大写十六进制；`' '.join(hex_bytes)` 用空格连接每个字节；`print` 输出整行。

样例：用 `hello.c`（共 80 字节）运行，前两行是：

```text
字节数: 80
00000000  23 69 6E 63 6C 75 64 65 20 3C 73 74 64 69 6F 2E
00000010  68 3E 0A 0A 69 6E 74 20 6D 61 69 6E 28 76 6F 69
```

第一行开头的 `23 69 6E 63 6C 75 64 65` 就是 `#include`，所以每行开头的 `00000000`、`00000010` 只是该行在文件中的偏移，不是数据的一部分。

**命令行入口：**

```python
import sys

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print(f"用法: python {sys.argv[0]} <文件路径>")
    else:
        with open(sys.argv[1], "rb") as f:
            content = f.read()
        hexdump(content)
```

- `sys.argv` 是字符串列表。运行 `python hexdump.py data.bin` 时，`sys.argv == ["hexdump.py", "data.bin"]`；`sys.argv[0]` 是脚本名，`sys.argv[1]` 是传入的文件名。
- `len(sys.argv) != 2` 表示没有恰好传入一个文件路径，这时打印用法、不打开文件。
- `if __name__ == "__main__":` 表示只有直接运行这个文件时才执行这一段；被其他文件 `import` 时不执行。
- 必须用 `"rb"` 而不是 `"r"`：`"rb"` 读出的是 `bytes`，不做任何文本解码；`"r"` 会把内容当文本，对任意二进制文件可能解码失败。

**边界推演：**

| 文件大小 | `head` | `range(0, len(head), 16)` | 十六进制行 |
|---|---|---|---|
| 0 字节 | `b''` | 不产生任何值 | 只打印 `字节数: 0` |
| 10 字节 | 全部 10 字节 | 只产生 `0` | 只一行，偏移 `00000000`，10 个字节 |
| 37 字节 | 全部 37 字节 | `0, 16, 32` | 3 行，最后一行从下标 32 开始，共 5 字节 |
| 64 字节 | 全部 64 字节 | `0, 16, 32, 48` | 4 行，每行 16 字节 |
| 80 字节 | 前 64 字节 | `0, 16, 32, 48` | 显示前 64 字节，但 `字节数` 仍为 80 |

---

## 10. 前几天踩过的坑

1. **覆盖内置函数名**：不要用 `min`、`max`、`sum` 当变量名；`mini`、`maxi`、`sumi` 这类名字可以，但更推荐 `smallest`、`largest`、`total`。
2. **最大值/最小值不能靠写死初值**：从 `nums[0]` 开始才适用于任意非空列表。
3. **空格统计**：`strip()` 只去掉首尾空白，不会去掉中间的 `"hello world"` 中的空格；忽略空格要在循环里 `if i == " ": continue`。
4. **重复赋值没必要**：`n = []` 后马上 `n = list(...)`，前一行是多余的；Python 变量不用先声明成某种类型。
5. **`b` 是 bytes 的标记**：`len(b"hello")` 是 5，不是 6；`bytes` 的下标是整数。
6. **字符数 ≠ 字节数**：`len("中") == 1`，`len("中".encode("utf-8")) == 3`。
7. **`range` 参数含义**：`range(0, len(head), 16)` 的终点是 `len(head)`，不是 16；步长是 16，不是 `len(head)`。
8. **列表推导式返回列表**：它不会打印，也不会自动 `join`；`hex_bytes` 的元素是字符串，整体是 `list`。
9. **十六进制转换要小心**：15 是 `0F` 不是 `0E`；`hex()` 返回小写带 `0x`，需要两位大写时用 `f"{b:02X}"`。
10. **读二进制文件用 `"rb"`**：`read()` 得到 bytes；显示文本才需要 `decode("utf-8")`。

---

## 11. 现在应该能做到

- [x] 看懂并写出简单的 `if`、`for`、`while`、函数。
- [x] 用 `list`、`dict` 完成求和、最值、计数和过滤。
- [x] 区分 `str` 与 `bytes`，完成 UTF-8 编解码并核对原文。
- [x] 把字节序列转成十六进制文本，或反向还原。
- [x] 用切片、`range`、列表推导式和 `join` 构造 hexdump 的每一行。
- [x] 说明 `hexdump.py` 的输入、处理、输出，以及 `sys.argv`、`"rb"`、`__main__` 的作用。

**接下来还没学的内容：** `struct.pack` / `struct.unpack` / `struct.calcsize`（自造并解析二进制记录，格式例 `<I4sH`）、异常与 traceback、`try/except`。这些留到下一次。
