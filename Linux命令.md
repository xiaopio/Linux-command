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

 -h 显示当前目录中文件个数或者文件大小，human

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

.	表示当前目录

..	表示上一级目录

~	表示HOME目录

### mkdir

创建新的目录（文件夹）

```shell
mkdir [-p] Linux路径
```

![image-20260123185654973](assets/image-20260123185654973.png)

-p 一次性创建多个层级的目录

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

空格进行翻页，Q退出查看

### cp

复制文件/文件夹

```shell
cp [-r] 参数1 参数2
	-r选项，可选，用于渎职文件夹使用，表示递归
	参数1，Linux路径，表示被复制的文件或文件夹
	参数2，Linux路径，表示要复制到哪里去
```

![image-20260123193329524](assets/image-20260123193329524.png)