
```python
  """读取文件并输出前 64 字节的十六进制视图。"""

import sys


def hexdump(data, limit=64):
    """data 是 bytes；limit 是最多显示的字节数。"""
    print(f"字节数: {len(data)}")


    head = data[:limit]     #截取从0到limit存在head
    for offset in range(0, len(head), 16):      #从0开始到len(head)，步长是16,
        chunk = head[offset:offset + 16]    
        hex_bytes = [f"{b:02X}" for b in chunk]     #遍历chunk中的每个字节b（整数），把它格式化成两位大写十六进制字符串，存入列表hex_bytes；这一步只生成列表，还没有打印和拼接。
        print(f"{offset:08X}  {' '.join(hex_bytes)}") #offset转8位十六进制，join用空格拼接起来
  

if __name__ == "__main__":      #入口
    if len(sys.argv) != 2:
        print(f"用法: python {sys.argv[0]} <文件路径>")
    else:
        with open(sys.argv[1], "rb") as f: #二进制打开文件
            content = f.read()   #读取文件
        hexdump(content)  #进入hexdump函数处理文件
```

输入是一个文件，输出文件前六十四字节的十六进制视图
文件只有十字节时输出全部十字节的十六进制图
**37 字节的情况**：`offset` 依次是 `0、16、32`；最后一块是下标 32～36，共 **5 字节**
**处理过程** open读入文件然后data读取前64字节 range每16字节读取一块 每字节格式化为十六进制 f"{offset:08X} 给每行加八位偏移 join加空格输出