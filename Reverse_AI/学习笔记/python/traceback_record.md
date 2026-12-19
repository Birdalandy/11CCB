# traceback 记录

- 日期：2026-12-19
- 脚本：`E:\计算机\python\我的代码_py\学习\struct_lab.py`
- 复现命令：

```powershell
python struct_lab.py no_such_dir\record.bin
```

## 故意制造的报错

修改前（还没有 `try/except`）的 traceback：

```text
Traceback (most recent call last):
  File "E:\计算机\python\我的代码_py\学习\struct_lab.py", line 11, in <module>
    with open(sys.argv[1],"wb") as f:
FileNotFoundError: [Errno 2] No such file or directory: 'no_such_dir\\record.bin'
```

读 traceback 时要抓住的信息：

| 项目 | 内容 |
|---|---|
| 出错文件 | `E:\计算机\python\我的代码_py\学习\struct_lab.py` |
| 行号 | 修改前第 11 行，`in <module>` |
| 出错语句 | `with open(sys.argv[1],"wb") as f:` |
| 异常类型 | `FileNotFoundError` |
| 异常消息 | `[Errno 2] No such file or directory: 'no_such_dir\\record.bin'` |

**原因：** `no_such_dir` 这个目录不存在，所以不能在其中创建 `record.bin`。这里不是 `record.bin` 文件本身不存在，而是它所在的目录不存在。读 traceback 时先看最后一行（异常类型和消息），再根据上面的文件名、行号和代码定位。

## 用 try/except 处理后的结果

把 `else:` 里的整段处理放进 `try:`，出错后不应继续的 `unpack` 和打印也一起放在 `try:` 里，再用 `except FileNotFoundError:` 捕获：

```python
try:
    with open(sys.argv[1], "wb") as f:
        f.write(raw)
    with open(sys.argv[1], "rb") as f:
        data = f.read()

    values = struct.unpack(fmt, data)
    print(values)
    record_id, name, score = values
    print(record_id, name, score)
except FileNotFoundError:
    print("错误：目录或文件不存在，请检查路径。")
```

运行结果：

```text
python struct_lab.py no_such_dir\record.bin
错误：目录或文件不存在，请检查路径。

python struct_lab.py record.bin
(1024, b'Lin\x00', 95)
1024 b'Lin\x00' 95
```

处理之后，路径错误时不再显示 traceback，而是给出友好提示；传入正确路径时仍能正常完成写入、读回和解包。
