#lionos
##常量
|常量名|描述|linux|windows|所属|
|---|---|---|---|---|
|O_RDONLY|只读模式|支持|支持|filemode|
|O_WRONLY|只写模式|支持|支持|filemode|
|O_RDWR|读写模式|支持|支持|filemode|
|O_APPEND|追加模式|支持|支持|filemode|
|O_CREAT|文件不存在情况下创建|支持|支持|filemode|
|O_TRUNC|截断文件|支持|支持|filemode|
|O_NONBLOCK|非阻塞模式|支持|不支持|filemode|
|O_EXCL|如果使用O_CREAT时文件存在，就返回错误信息|支持|支持|filemode|
|SEEK_SET|开头开头|支持|支持|whence|
|SEEK_CUR|当前位置|支持|支持|whence|
|SEEK_END|文件末尾|支持|支持|whence|
|EOF|文件读取结束标志位|支持|支持|EOF|
|S_IFIFO|fifo管道|支持|支持|filetype|
|S_IFCHR|字符文件|支持|支持|filetype|
|S_IFDIR|文件夹|支持|支持|filetype|
|S_IFBLK|块文件|支持|支持|filetype|
|S_IFREG|一般文件|支持|支持|filetype|
|S_IFSOCK|socket|支持|不支持|filetype|
|S_IFLNK|符号连接|支持|不支持|filetype|
|F_OK|是否存在|支持|支持|accessmode|
|R_OK|是否读权限|支持|支持|accessmode|
|W_OK|是否写权限|支持|支持|accessmode|
|X_OK|是否执行权限|支持|支持|accessmode|
|S_IRWXU|当前用户读写执行权限|支持|支持|perm|
|S_IRUSR|当前用户读权限|支持|支持|perm|
|S_IWUSR|当前用户写权限|支持|支持|perm|
|S_IXUSR|当前用户执行权限|支持|支持|perm|
|S_IRWXG|当前所属组成员读写执行权限|支持|不支持|perm|
|S_IRGRP|当前所属组成员读权限|支持|不支持|perm|
|S_IWGRP|当前所属组成员写权限|支持|不支持|perm|
|S_IXGRP|当前所属组成员执行权限|支持|不支持|perm|
|S_IRWXO|其他用户读写执行权限|支持|不支持|perm|
|S_IROTH|其他用户读权限|支持|不支持|perm|
|S_IWOTH|其他用户写权限|支持|不支持|perm|
|S_IXOTH|其他用户执行权限|支持|不支持|perm|
##Gethostname
    hostname, err = lionos.Gethostname()
    获取当前系统host名
##Getpagesize
    pagesize = lionos.Getpagesize()
    获取系统页大小
##Getlogin
    loginname = lionos.Getlogin()
    获取当前系统的登录用户名
##Getenv
    envval = lionos.Getenv([key])
    Getenv检索并返回名为key的环境变量的值。如果不存在该环境变量会返回空字符串。
    如果key为nil，则获取所有的环境变量，返回一个表。
    如果key为具体的值，则返回对应的环境变量的值。
##Setenv
    err = lionos.Setenv(key, value)
    Setenv设置名为key的环境变量。设置的环境变量只对本进程有效。
##Cleanenv
   err = lionos.Cleanenv(key)
    Clearenv删除key对应的环境变量。
##Getuid
    uid = lionos.Getuid()
    Getuid返回调用者的用户ID。。windows 返回-1
##Geteuid
    euid = lionos.Geteuid()
    Geteuid返回调用者的有效用户ID。windows 返回-1
##Getgid
    gid = lionos.Getgid()
    Getgid返回调用者的组ID。windows返回-1
##Getegid
    egid = lionos.Getegid()
    Getegid返回调用者的有效组ID。windows 返回-1
##Getgroups
    groups, err = lionos.Getgroups()
    Getgroups返回调用者所属的所有用户组的组ID。windows 直接返回错误。
##Getpid
    pid = lionos.Getpid()
    Getpid返回调用者所在进程的进程ID。
##Getppid
    ppid = lionos. Getppid()
    Getppid返回调用者所在进程的父进程的进程ID。
##Getcwd
    cwd,err = lionos.Getcwd()
    Getwd返回一个对应当前工作目录的根路径。
##Chdir
    err = lionos.Chdir(dir)
    Chdir将当前工作目录修改为dir指定的目录。
##Mkdir
    err = lionos.Mkdir(dir, perm)
    Mkdir使用指定的权限和名称创建一个目录。perm的取值请参考常量里面所属为perm。
##Rmdir
    err = lionos.Rmdir(dir)
    Rmdir删除dir所指的目录。
##Chmod
    err = lionos.Chmod(path,perm)
    Chmod修改文件的模式。perm的取值请参考常量里面所属为perm。
##Abspath
    path, err = lionos.Abspath(file)
    Abspath返回file路径/文件的绝对路径
##Readdir
    dirtable, err = lionos.Readdir(dir)
    Readdir读取目录dir的内容，返回一个数组table。
##Access
    ok, err = lionos.Access(path,access)
    Access返回path指向的目录或文件是否有access权限。access的取值请参考常量里面所属为access。
##Isexist
    exist = lionos.Isexist(path)
    Isexist返回一个布尔值说明是否表示一个文件或目录存在。
##Isnotexist
    Isnotexist返回一个布尔值说明是否表示一个文件或目录不存在
##Remove
    err = lionos.Remove(file)
    Remove删除文件file。
##Rename
    err = lionos.Rename(oldname, newname)
    Rename修改一个文件的名字。
##Copyfile
    err = lionos.Copyfile(oldfile, newfile)
    Copyfile拷贝oldfile为新文件newfile。
##Samefile
    ok = lionos.Samefile(fi1,fi2)
    SameFile返回fi1和fi2是否在描述同一个文件。例如，在Unix这表示二者底层结构的设备和索引节点是相同的；在其他系统中可能是根据路径名确定的。其他情况下，它会返回假。
##Link
    err = lionos.Link(oldname, newname)
    Link创建一个名为newname指向oldname的硬链接。
##Symlink
    err = lionos.Symlink(oldname, newname)
    Symlink创建一个名为newname指向oldname的符号链接。
##Readlink
    reallink, err = lionos.Readlink(name)
    Readlink获取name指定的符号链接文件指向的文件的路径。
##Unlink
    err = lionos.Unlink(file)
    Unlink从文件系统中中删除一个名字，若这个名字是指向这个文件的最后一个链接，并且没有进程处于打开这个文件的状态，则删除这个文件，释放这个文件占用的空间。如果这个名字是指向这个文件的最后一个链接，但有某个进程处于打开这个文件的状态，则暂时不删除这个文件，要等到打开这个文件的进程关闭这个文件的文件描述符后才删除这个文件。如果这个名字指向一个符号链接，则删除这个符号链接。如果这个名字指向一个socket、fifo或者一个设备，则这个socket、fifo、设备的名字被删除，当时打开这些socke、fifo、设备的进程仍然可以使用它们。
    windows不支持该函数
##stat
   m, err = lionos.Stat(f)
    Stat返回描述文件f的相关类型。
###Isregular
   isregular = m:Isregular()
   Isregular报告m是否是一个普通文件。
###Isdir
    isdir = m:Isdir()
    IsDir报告m是否是一个目录。
###Perm
    perm = m:Perm()
    Perm方法返回m的Unix权限位。
###Size
    size = m:Size()
    Size方法返回m的大小
###Getmodtime
    modifytime = m:Getmodtime()
    Getmodtime返回m的更新时间
###Getcreatetime
    createtiem = m:Getcreatetime()
    Getcreatetime获取m的创建时间
###Getlastaccesstime
    lastaccesstime = m:Getlastaccesstime()
    Getlastaccesstime获取m的最后访问时间
###Gettype
    filetype = m:Gettype()
    Gettype获取m的文件类型。filetype对应常量所属为filetype的值。
##Open Openfile Create
    Open打开一个文件用于读取。如果操作成功，返回的文件对象的方法可用于读取数据；对应的文件描述符具有lionos.O_RDONLY模式。
```
local fd = lionos.Open(file)
```
    OpenFile是一个更一般性的文件打开函数，大多数调用者都应用Open或Create代替本函数。它会使用指定的选项（如lionos.O_RDONLY等）、指定的模式（如0666等）打开指定名称的文件。
```
local fd = lionos.OpenFile(file, mode, perm)
```
    Create采用模式0666（任何人都可读写，不可执行）创建一个名为name的文件，如果文件已存在会截断它（为空文件）。
```
local fd = lionos.Create(file)
```
###Name
    local name = fd:Name()
    Name返回文件名称
###stat
    local stat = fd:Stat()
    local size = stat:Size()
    Stat返回描述文件file的底层信息。请参考上面的Stat函数
###Fd
    local fd = fd:Fd()
    Fd返回与文件f对应的整数类型的Unix文件描述符。
###Chdir
    local err = fd:Chdir()
    Chdir将当前工作目录修改为f，f必须是一个目录。
###Chmod
    local err = fd:Chmod()
    Chmod修改文件的模式。
###Chown
    local err = fd:Chown(uid, gid)
    Chown修改文件的用户ID和组ID。
###Sync
    local err = fd:Sync()
    Sync递交文件的当前内容进行稳定的存储。一般来说，这表示将文件系统的最近写入的数据在内存中的拷贝刷新到硬盘中稳定保存。
###Readdir
    local dir_table,err = fd:Readdir()
    Readdir读取目录file的内容。file必须为目录。返回包含所有该目录下所有内容的表。
###Truncate
    local err = fd:Truncate(size)
    Truncate改变文件的大小.它会改变当前IO的位置。
###Read
    local readmsg, err = fd:Read(readmod)
    Read方法从file中读取数据并返回。
    readmod取值："*all"读取file的所有内容 "*line"读取file的一行内容 "*n" n标示数字，读取的字节数
###Readat
    local readmsg,err = fd:Read(readmod, offset, whence)
    Readat方法从file指定的位置读取数据并返回。用法请参考Read。
###Write
    local writenum, err = fd:Write(data)
    Write函数向file中写入data内容。
###Writeat
    local writenum, err = fd:Writeat(data)
    Writeat函数向file指定的位置写入data内容
###Writestring
    local writenum ,err = fd:Writestring(data)
    Writestrin同Write函数。
###Writestringat
    local writenum, err = fd:Writestringat(data, offset, whence)
    Writstringat同Writestringat。
###Seek
    local newoffset, err = fd:Seek(offset, whence)
    Seek设置下一次读/写的位置。offset为相对偏移量，而whence决定相对位置：0为相对文件开头，1为相对当前位置，2为相对文件结尾。
    它返回新的偏移量（相对开头）和可能的错误。
###Close
    fd:Close()
    关闭file文件描述符。调用者可以不调用该函数，已经设置了对应的元表__gc为该函数。在gc的时候会自动调用。