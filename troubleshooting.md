# 常见问题解答

* [启动报错](#启动报错)

## 启动报错

```
Traceback (most recent call last):
File "wukong.py", line 2, in 
from snowboy import snowboydecoder
File "/home/pi/wukong-robot/snowboy/snowboydecoder.py", line 5, in 
from . import snowboydetect
File "/home/pi/wukong-robot/snowboy/snowboydetect.py", line 17, in 
_snowboydetect = swig_import_helper()
File "/home/pi/wukong-robot/snowboy/snowboydetect.py", line 16, in swig_import_helper
return importlib.import_module('_snowboydetect')
File "/usr/lib/python2.7/importlib/**init**.py", line 37, in import_module
**import**(name)
ImportError: No module named _snowboydetect
```

答：你需要确保两个事情：

1. 使用 Python 3 执行本程序；
2. 确保用上了平台可用的 _snowboydetect.so 包。建议[自行编译](https://github.com/wzpan/wukong-robot/wiki/install#4-%E7%BC%96%E8%AF%91-_snowboydetectso)一个。