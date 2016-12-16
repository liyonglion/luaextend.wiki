# path
## Isabs
    isabs = path.Isabs(path)
    IsAbs返回路径是否是一个绝对路径。
### Example
```
package.cpath = package.cpath .. ";/usr/local/luaextend/path/?.so"
local path = require("path")
local isabs = path.Isabs("/tmp")
```
##Splitpath
    dir,file = path.Splitpath(path)
    函数将路径从最后一个路径分隔符后面位置分隔为两个部分（dir和file）并返回。如果路径中没有路径分隔符，函数返回值dir会设为空字符串，file会设为path。两个返回值满足path == dir+file
###Example
```
package.cpath = package.cpath .. ";/usr/local/luaextend/path/?.so"
local path = require("path")
local dir,file = path.Splitpath("/tmp/test.txt")
print(dir, file)--/tmp  test.txt
```
##Join
    filepath = path.Join({path1, path2,path3})
    Join函数可以将任意数量的路径元素放入一个单一路径里，会根据需要添加路径分隔符。
###Example
```
package.cpath = package.cpath .. ";/usr/local/luaextend/path/?.so"
local path = require("path")
local pathtb = {"/","tmp","1234"}
local path1 = path.Join(pathtb)
print(path1)--/tmp/1234
```
##Dir
    dir = path.Dir(path)
    Dir返回路径除去最后一个路径元素的部分，即该路径最后一个元素所在的目录。如果路径是空字符串，会返回"."；如果路径由1到多个路径分隔符后跟0到多个非路径分隔符字符组成，会返回单个路径分隔符；其他任何情况下都不会返回以路径分隔符结尾的路径。
###Example
```
package.cpath = package.cpath .. ";/usr/local/luaextend/path/?.so"
local path = require("path")
local a = "/tmp/"
local path1 = path.Dir(a)
print(path1)--/tmp
a = "/tmp/test"
path1 = path.Dir(a)
print(path1)--/tmp
```
##Base
    base = path.Base(path)
    Base函数返回路径的最后一个元素。在提取元素前会求掉末尾的路径分隔符。如果路径是""，会返回"."；如果路径是只有一个斜杆构成，会返回单个路径分隔符。
###Example
```
package.cpath = package.cpath .. ";/usr/local/luaextend/path/?.so"
local path = require("path")
local a = "/tmp/"
local path1 = path.Base(a)
print(path1)--tmp
a = "."
path1 = path.Base(a)
print(path1)--.
a = "/"
path1 = path.Base(a)
print(path1)--/
```
##Ext
    ext = path.Ext(path)
    Ext函数返回path文件扩展名。返回值是路径最后一个路径元素的最后一个'.'起始的后缀（包括'.'）。如果该元素没有'.'会返回空字符串。
###Example
```
package.cpath = package.cpath .. ";/usr/local/luaextend/path/?.so"
local path = require("path")
local a = "/tmp/test.txt"
local path1 = path.Ext(a)
print(path1)--txt
```
##Clean
    cleanpath = path.Clean(path)
    Clean函数通过单纯的词法操作返回和path代表同一地址的最短路径。
它会不断的依次应用如下的规则，直到不能再进行任何处理：

1. 将连续的多个路径分隔符替换为单个路径分隔符
1. 剔除每一个.路径名元素（代表当前目录）
1. 剔除每一个路径内的..路径名元素（代表父目录）和它前面的非..路径名元素
1. 剔除开始一个根路径的..路径名元素，即将路径开始处的"/.."替换为"/"（假设路径分隔符是'/'）
###Example
```
package.cpath = package.cpath .. ";/usr/local/luaextend/path/?.so"
local path = require("path")
local a = "//../workspace/lion/../.././test"
local path1 = path.Clean(a)
print(path1)--/test
```
##Abs
    abspath, err = path.Abs(path)
    Abs函数返回path代表的绝对路径，如果path不是绝对路径，会加入当前工作目录以使之成为绝对路径。因为硬链接的存在，不能保证返回的绝对路径是唯一指向该地址的绝对路径。
###Example
```
package.cpath = package.cpath .. ";/usr/local/luaextend/path/?.so"
local path = require("path")
local a = "./"
local path1 = path.Abs(a)
if err ~= nil then
    print(err)
    return
end
print(path1)--/mnt/share/lion/sample/path
```
##Fromslash
    fromslashpath = path.Frmslash(path)
    FromSlash函数将path中的斜杠（'/'）替换为路径分隔符并返回替换结果，多个斜杠会替换为多个路径分隔符。
###Example
```
package.cpath = package.cpath .. ";/usr/local/luaextend/path/?.so"
local path = require("path")
local a = "/workspace/luaworkspace/"
local path1 = path.Fromslash(a)
print(path1)--/workspace/luaworkspace/
```
##Toslash
    toslashpath = path.Toslash(path)
    ToSlash函数将path中的路径分隔符替换为斜杠（'/'）并返回替换结果，多个路径分隔符会替换为多个斜杠。
###Example
```
package.cpath = package.cpath .. ";/usr/local/luaextend/path/?.so"
local path = require("path")
local a = "/workspace/luaworkspace/"
local path1 = path.Toslash(a)
print(path1)--/workspace/luaworkspace/
```
##Volumename
    volumename = path.Volumename(path)
###Example
```
package.cpath = package.cpath .. ";/usr/local/luaextend/path/?.so"
local path = require("path")
local a = "/workspace/luaworkspace/"
local path1 = path.Volumename(a)
print(path1)--/
```