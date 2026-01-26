# Linux命令

### ls

列出当前目录下的内容，list

```shell
ls [ -a -l -h] [ Linux路径 ]
```

![image-20260122210750865](assets/image-20260122210750865.png)

#### ls -a 

all 列出全部文件（包括隐藏文件和文件夹）

![image-20260122211012738](assets/image-20260122211012738.png#pic_left)

#### ls -l

以列表的形式（竖向排列）展示内容，并展示更多信息，long

![image-20260122211221864](assets/image-20260122211221864.png)

#### ls -lh

 `-h` 显示当前目录中文件个数或者文件大小，human

![image-20260122212046255](assets/image-20260122212046255.png)

### cd

切换工作目录，change directory

```shell
cd [Linux路径]
```

![image-20260122215006184](assets/image-20260122215006184.png)

### pwd

查看当前工作目录，print work directory

![image-20260122215215783](assets/image-20260122215215783.png)

特殊路径符

`.`	表示当前目录

`..`	表示上一级目录

`~`	表示HOME目录

### mkdir

创建新的目录（文件夹）

```shell
mkdir [-p] Linux路径
```

![image-20260123185654973](assets/image-20260123185654973.png)

`-p` 一次性创建多个层级的目录

​    ![image-20260123190303088](assets/image-20260123190303088.png)

### touch

创建文件

```shell
touch Linux路径
```

![image-20260123191951315](assets/image-20260123191951315.png)

### cat

查看文件内容（直接将内容全部显示出来）

```shell
cat Linux路径
```

![image-20260123192241933](assets/image-20260123192241933.png)

### more

查看文件内容（支持翻页，如果文件内容过多，可以一页一页展示）

```shell
more Linux路径
```

![image-20260123192626454](assets/image-20260123192626454.png)

`空格`进行翻页，`Q`退出查看

### cp

复制文件/文件夹

```shell
cp [-r] 参数1 参数2
	-r选项，可选，用于复制文件夹使用，表示递归
	参数1，Linux路径，表示被复制的文件或文件夹
	参数2，Linux路径，表示要复制到哪里去
```

![image-20260123193329524](assets/image-20260123193329524.png)

![image-20260125192940045](assets/image-20260125192940045.png)

### mv

移动文件或文件夹

```shell
mv 参数1 参数2
	参数1，Linux路径，表示被移动的文件或文件夹
	参数2，Linux路径，表示要移动去的地方，如果目标不存在，则进行改名，确保目标存在
```

![image-20260125193353891](assets/image-20260125193353891.png)

![image-20260125193724888](assets/image-20260125193724888.png)

相当于Windows中的剪切

![image-20260125193930015](assets/image-20260125193930015.png)

如果目标不存在，则为改名操作

### rm

删除文件或文件夹

```shell
rm [-r -f] 参数1 参数2 ...... 参数N
	同cp命令一样，-r选项用于删除文件夹
	-f表示force，强制删除（不会弹出提示确认信息）
		普通用户删除内容不会弹出提示，只有root管理员用户删除内容会有提示
		所以一般普通用户用不到-f选项
	参数1、参数2、......、参数N表示要删除的文件或文件夹路径，按照空格隔开
```

![image-20260125194622344](assets/image-20260125194622344.png)

#### 通配符 *

- 符号 `*` 表示通配符，即匹配任意内容（包含空），示例：
- `test*`，表示匹配任何以test开头的内容
- `*test`，表示匹配任何以test结尾的内容
- `*test*`，表示匹配任何包含test的内容

![image-20260125195252136](assets/image-20260125195252136.png)

### which

查找可执行文件的绝对路径

```shell
which 要查找的命令
```

![image-20260126200231957](assets/image-20260126200231957.png)

### find

按文件名查找文件

```shell
find 起始路径 -name "被查找文件名"
	支持通配符
```

![image-20260126200742096](assets/image-20260126200742096.png)

按文件大小查找文件

```shell
find 起始路径 -size +|-n[kMG]
	+\-表示大于和小于
	n表示大小数字
	kMG是大小单位，k(小写字母)表示kb，M表示MB，G表示GB
```

示例：

```shell
查找小于10kb的文件：find / -size -10k
查找大于100MB的文件：find / -size +100M
查找大于1GB的文件：find / -size +1G
```

![image-20260126201708551](assets/image-20260126201708551.png)