# 12-19 Python 课堂笔记：struct、异常、JSON 与 HTTP

> 今天已经能照示例跑通脚本，但还没有真正理解流程。这份笔记只保留主线，复习时请合上代码，按“先用自己的话讲一遍，再独立写一遍”的顺序来。

## 0. 今天完成了什么

- `struct_lab.py`：把一条记录打包成二进制、写入文件、读回并解包。
- `traceback_record.md`：记录一次 `FileNotFoundError`，再用 `try/except` 改成友好提示。
- `http_get.py`：向本地 HTTP 服务发 GET，打印状态码、响应头、响应体，并解析 JSON。

---

## 1. `struct`：Python 数据和二进制之间

目标：把 `id`、`name`、`score` 三个字段按约定写成一段固定格式的字节。

```python
import struct

fmt = "<I4sH"
print(struct.calcsize(fmt))   # 10

raw = struct.pack(fmt, 1024, b"Lin", 95)
print(raw.hex())              # 000400004c696e005f00
```

格式串 `<I4sH`：

| 部分 | 含义 | 字节数 |
|---|---|---:|
| `<` | 小端字节序、标准大小、不对齐填充 | — |
| `I` | 无符号整数（unsigned int） | 4 |
| `4s` | 定长 4 字节的 bytes | 4 |
| `H` | 无符号短整数（unsigned short） | 2 |

要点：

- `struct.calcsize(fmt)`：计算这个格式占多少字节；`4+4+2=10`。
- `struct.pack(fmt, ...)`：把 Python 值打包成 `bytes`。
- 格式里的 `s` 需要 **bytes**，所以传 `b"Lin"` 而不是 `"Lin"`。
- `4s` 固定占 4 字节：`b"Lin"` 只有 3 字节，会补一个 `\x00`；如果传 `b"Lin "`，第 4 字节是空格。
- 每种字段类型要和格式符匹配，长度也要按格式串计算。

### 写入文件再读回

```python
with open("record.bin", "wb") as f:   # wb：写 bytes
    f.write(raw)

with open("record.bin", "rb") as f:   # rb：读 bytes
    data = f.read()

values = struct.unpack(fmt, data)
print(values)   # (1024, b'Lin\x00', 95)
```

- `struct.unpack(fmt, bytes)` 返回一个 **元组**，这里是 3 个元素。
- 元组里的 `name` 仍然是 `bytes`：`b'Lin\x00'`。补零并不会因为解包而消失。
- 如果想打印成文本，要先去掉补零再解码：`name.rstrip(b"\x00").decode("ascii")`。
- `unpack` 要求数据长度和格式串一致；长度不对会抛出 `struct.error`。
- 相对路径 `"record.bin"` 是相对**运行命令时的当前目录**，不是相对脚本所在目录。

---

## 2. `sys.argv`：从命令行拿参数

运行：

```powershell
python struct_lab.py record.bin
```

此时：

```python
sys.argv == ["struct_lab.py", "record.bin"]
```

- `sys.argv[0]`：脚本名（可能是完整路径）
- `sys.argv[1]`：传入的第一个参数 `"record.bin"`
- `len(sys.argv) == 2` 表示恰好传入了一个参数。

常用入口结构：

```python
if len(sys.argv) != 2:
    print(f"用法: python {sys.argv[0]} <文件路径>")
else:
    # 真正的工作放在这里
    ...
```

**缩进非常重要。** 判断参数不足时，`else` 里的所有工作都不能执行；`unpack` 和打印也要在 `else` 里面。之前程序出现“打印了用法后仍继续解包”，就是因为 `unpack` 写在了 `else` 外面。`http_get.py` 里用的是另一种写法：提示用法后用 `sys.exit(1)` 立即结束程序，效果相同。

---

## 3. 异常与 traceback

故意传一个不存在的目录：

```powershell
python struct_lab.py no_such_dir\record.bin
```

报错的关键信息：

```text
File "E:\计算机\python\我的代码_py\学习\struct_lab.py", line 11, in <module>
    with open(sys.argv[1],"wb") as f:
FileNotFoundError: [Errno 2] No such file or directory: 'no_such_dir\\record.bin'
```

读 traceback 的顺序：

1. 看**最后一行**：异常类型 `FileNotFoundError`，以及消息 `No such file or directory: 'no_such_dir\\record.bin'`；
2. 往上找到出错文件、行号 `line 11`、代码；
3. 这里的错误原因是 **目录 `no_such_dir` 不存在**，不是 `record.bin` 本身不存在。`"wb"` 可以创建不存在的文件，但不能在没有父目录的地方创建文件。

处理方式：

```python
try:
    with open(sys.argv[1], "wb") as f:
        f.write(raw)
    with open(sys.argv[1], "rb") as f:
        data = f.read()

    values = struct.unpack(fmt, data)
    print(values)
except FileNotFoundError:
    print("错误：目录或文件不存在，请检查路径。")
```

- `try:` 放可能出错的代码；`except FileNotFoundError:` 只在发生这一种异常时执行。
- 要把后面依赖 `data` 的解包、打印也放进 `try:`，否则出错后程序会继续运行并因 `data` 未定义再次报错。
- 捕获错误后不应该掩盖所有问题：这里只捕获预期的 `FileNotFoundError`，其他错误仍会暴露出来。

---

## 4. JSON：文本格式与 Python 数据

```python
import json

text = '{"name": "C", "ok": true}'
data = json.loads(text)       # JSON 文本 -> Python 字典

print(data)                   # {'name': 'C', 'ok': True}
print(data["name"])           # C
print(data["ok"])             # True，bool

back = json.dumps(data)       # Python 数据 -> JSON 文本
print(back)                   # {"name": "C", "ok": true}
print(type(back))             # <class 'str'>
```

对应关系：

| JSON | Python |
|---|---|
| 对象 `{...}` | `dict` |
| 数组 `[...]` | `list` |
| `true` / `false` | `True` / `False` |
| `null` | `None` |

- JSON 的布尔值是小写 `true`/`false`，解析到 Python 后才是 `True`/`False`。
- `json.loads` 处理的是字符串；`json.dumps` 返回的也是字符串。
- 在 HTTP 中，服务器返回的 JSON 响应体先 `.decode("utf-8")` 变成字符串，再交给 `json.loads`。

---

## 5. 本地 HTTP 服务与 `urllib.request`

两个终端的分工：

- **终端 1（服务端）**：在 `cs_day12_19\http_demo` 目录运行 `python -m http.server 8000`，保持开着；
- **终端 2（客户端）**：运行 `http_get.py` 向 `http://127.0.0.1:8000/hello.txt` 或 `/data.json` 发请求。

`urllib.request.urlopen` 的核心：

```python
import urllib.request

url = "http://127.0.0.1:8000/hello.txt"

with urllib.request.urlopen(url) as response:
    status = response.status       # 200
    headers = response.headers     # 响应头
    raw = response.read()          # bytes

body = raw.decode("utf-8")
print(status)
print(headers)
print(body)
```

- `urlopen(url)` 默认就是发 GET 请求。
- `.status` 是状态码，`200` 表示成功。
- `.headers` 是响应头，`Content-type` 说明响应体类型：`hello.txt` 是 `text/plain`，`data.json` 是 `application/json`。
- `.read()` 返回的是 **bytes**；要当文本看需要 `.decode("utf-8")`。
- `with` 结束时自动关闭响应。
- 网络错误可以用 `try/except urllib.error.URLError` 捕获并打印提示。

`http_get.py` 的整体流程：

```text
sys.argv 拿 URL
  → urlopen 发 GET
  → 取 status / headers / read() 的 bytes
  → decode 成文本，打印状态码、响应头、响应体
  → 如果 URL 以 .json 结尾，用 json.loads(body) 解析成字典并读取字段
```

实际验证结果：

- `/hello.txt` → 状态码 200，`Content-type: text/plain`，响应体 `Hello, HTTP! This is a local demo.`
- `/data.json` → 状态码 200，`Content-type: application/json`，解析为 `{'name': 'C', 'ok': True}`，`name = C`，`ok = True`

---

## 6. 现在还没完全理解的地方 → 明天怎么补

今天不是没做出来，而是“照着步骤能跑，合上答案还讲不清”。先重点补下面四件事：

1. **`struct` 格式串**：合上代码，解释 `<I4sH` 每个部分的含义，并说出 `calcsize`、`pack`、`unpack` 的输入和返回类型。
2. **程序流程和缩进**：从空文件重写 `struct_lab.py`，写出“读参数 → 写文件 → 读回 → 解包 → 打印”的流程；特别确认 `unpack` 和打印都在正确分支内。
3. **异常**：能说出 `try/except` 为什么要把依赖出错结果的后续代码也包进去，以及 traceback 的最后一行在告诉你什么。
4. **HTTP 与 JSON**：能不看笔记说出 `urlopen → response.status/headers/read → decode → json.loads` 每一步得到什么类型。

复习顺序建议：先读这份笔记，再合上笔记重写 `struct_lab.py` 的核心流程，最后用自己的话讲一遍 `http_get.py`。能独立讲清并重写，再进入后面的 `requests`、更多逆向脚本。
