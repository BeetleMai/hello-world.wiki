
如果要在mac上使用vim，macvim是不错的选择。

macvim主页：https://macvim-dev.github.io/macvim/

## 安装 

可以下载dmp安装，或者使用homebrew安装。

dmp文件可以在主页的下载入口找到，安装后会在启动器添加macvim，建议使用这种方法安装。

使用homebrew安装则输入如下命令，安装后在终端输入`mvim`启动macvim。
`brew install macvim -- --with-override-system-vim --with-lua --with-luajit`
* 选项 \-\- 是啥意思？写法如此，不这样写，会提示后面的选项不存在 
* 选项 \-\-with-override-system-vim 按字面理解 
* 选项 \-\-with-lua 大概是添加对lua的支持吧，也可以不加，也可以加其它的
* 选项 \-\-with-luajit 同上 

使用homebrew安装方法我参考了： https://www.zhihu.com/question/34113076 

选项 \-\- 我参考了： https://github.com/skwp/dotfiles/issues/817 中GuyChueng的回答

## 配置和按键  

如同其它平台，在 ~ 目录下建立配置文件 .vimrc 。

### 目录树

目录树需要插件NERDTree。NERDTree 主页： https://www.vim.org/scripts/script.php?script_id=1658 ，在主页可以下载到 NERD_tree.zip文件。

在 ~ 目录下建立文件夹 .vim ，并将zip文件解压到该文件夹下，即完成该插件的安装。

命令模式下输入 `NERDTree` 即在窗口左侧展示目录树。

常用快捷键如下：
* ctrl - w - w，在目录树区域和文件区域之间切换 
* 在目录树区域，同样可用 j k h l 控制光标 
* 当选中目录时，按 o 可以打开/收起目录 
* 当选中文件时，按 o 可以打开文件，按 t 可以在新标签页打开文件 

常用配置如下：
```
"" 启动的时候默认开启 NERDTree（au 即 autocmd）
au VimEnter * NERDTree
"" 显示隐藏文件
let NERDTreeShowHidden=1
"" 按F3调出/隐藏 NERDTree
map <F3> :NERDTreeToggle<CR>
```

### 标签页

命令模式下 `t 文件名` 可以在新标签页打开文件。

以程序方式使用macvim时，也可以用快捷键 cmd - t 新建标签。

注意每个标签的目录树时独立的。

## 附 

一个简单的配置文件
```
```

（完）






