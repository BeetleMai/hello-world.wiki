
## 准备工作 

建议多使用快捷键， windows 和 mac 的快捷键不同，一般 windows 的 ctrl 和 mac 的 cmd 等价，下文中括号内是 mac 的快捷键。

打开命令面板： shift + ctrl + p （ shift + cmd + p ），包含菜单全部功能，不需要用鼠标。

编辑器的很多扩展功能通过插件实现，先安装Package Control以便安装插件。 打开命令面板，搜索并选择 Install Package Control ，按 enter 即可安装Package Control。

安装后Package Control后，打开命令面板并输入 Install Package ，即可搜索并安装插件。 

中文菜单

在安装插件页搜索 ChinsesLocalizations 并安装。

安装后，你可以：
> 请使用主菜单的 帮助 - Language 子菜单来切换语言。 目前支持简体中文、繁体中文、日本語。 
> 要换回英语不需要卸载本插件，请直接从菜单切换英文。

------

## 版面布局

目录树

选择菜单：文件 - 打开文件夹，选择文件夹后，即在左侧展示目录树。 

分组

分组相当于“多窗口”，选择菜单：视图 - 分组 - 新建组，即可新建一个窗口。用 ctrl + 数字 切换分组。

------

## 视图

放大/缩小

放大文字： ctrl + ，缩小文字： ctrl - 。

隐藏菜单

视图 - 显示/隐藏菜单栏，隐藏后按 alt 可调出菜单。 

------

## 编辑 

### 字符编码

utf-8编码内容可能被显示为乱码，可在安装插件页搜索 ConvertToUTF8 并安装，安装后即可正确显示，并在文件菜单下增加转码菜单“Set File Eocoding to”。

gbk编码内容可能被显示为乱码，可在安装插件页搜索 GBK Support 并安装，安装后即可正确显示。

设定默认字符编码：首选项 - 设置 - User页，添加以下内容：
```
// 默认编码为UTF8
"default_encoding": "UTF-8"
```

### 缩进

自动缩进

首选项 - 设置 - User ，添加以下内容：
```
// 把 Tab 转换成空格
"translate_tabs_to_spaces": true, 
// 把 Tab 转换成4个空格
"tab_size": 4,
// 显示空白字符
"draw_white_space": "all"
```

手动缩进

缩进： tab ，反缩进： shift + tab ，可选中多行缩进/反缩进。 

### 自动完成

首选项 - 设置 - User ，添加以下内容：
```
// 自动完成
"auto_complete_commit_on_tab": true
```

### 查找和替换

快捷键操作

用 shift + 左/右方向  选择关键字， 再按 ctrl + d  为非全字匹配选中，不选择直接按 ctrl + d 为全字匹配选中。

查找下一个选中的内容： F3 （ cmd + G ），查找上一个： shift + F3 （ shift + cmd + G ），查找全部：Alt + F3 （ ctrl + cmd + G ）。

替换：查找后，输入内容就会替换查找内容，查找全部后输入内容即“全部替换”。

使用vim模式时，请在编辑模式下做上述操作。

界面操作

展示查找界面： ctrl + f

展示替换界面： ctrl + h

查找下一个： enter

查找上一个： shift + enter 

查找全部： alt + enter 

替换：（ alt + cmd + f ）

替换当前： ctrl + shift + h （ alt + cmd + e ）

替换全部： ctrl + alt + enter （ ctrl + alt + enter ）

开关大小写敏感： alt + c （ alt + cmd + c ）

全字匹配： alt + w （ alt + cmd + w ）

使用正则： alt + r （ alt + cmd + r ）

### vim 模式

打开 vim ：首选项 - 设置 - User ，将 ignored_packages 取值设置为空列表。 

在 vim 模式下，默认是编辑模式，按 esc 即进入命令模式。

关闭 vim：首选项 - 设置 - User ，将 ignored_packages 取值设置为"Vintage"。

### JSON格式化

安装插件：pretty json

选中JSON内容，按 ctrl + alt + J 格式化JSON，按 ctrl + alt + M 为紧凑形式。
