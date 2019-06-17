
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
"" syntax on
syn on

"" autoindent
set ai

"" with range number
set nu

"" wrap the line
set wrap

"" 中文编码设置
"" 参考自：http://edyfox.codecarver.org/html/vim_fileencodings_detection.html
"" encoding 是Vim内部使用的字符编码方式。当我们设置了encoding之后，Vim内部所有的 buffer、寄存器、脚本中的字符串等，全都使用这个编码。Vim 在工作的时候，如果编码方式与它的内部编码不一致，它会先把编码转换成内部编码。一般设置为utf-8。
"" termencoding是Vim用于屏幕显示的编码，在显示的时候，Vim会把内部编码转换为屏幕编码，再用于输出。内部编码中含有无法转换为屏幕编码的字符时，该字符会变成问号，但不会影响对它的编辑操作。如果termencoding没有设置，则直接使用encoding不进行转换。请根据实际使用的终端设定。
"" 当 Vim 从磁盘上读取文件的时候，会对文件的编码进行探测。如果文件的编码方式和Vim的内部编码方式不同，Vim就会对编码进行转换。转换完毕后，Vim会将 fileencoding选项设置为文件的编码。所以不预先设置该选项，当需要对文件转码时，请在打开文件后使用该选项。
"" 编码的自动识别是通过设置fileencodings实现的，注意是复数形式。fileencodings是一个用逗号分隔的列表，列表中的每一项是一种编码的名称。当我们打开文件的时候，Vim按顺序使用fileencodings中的编码进行尝试解码，如果成功的话，就使用该编码方式进行解码，并将fileencoding设置为这个值，如果失败的话，就继续试验下一个编码。
set encoding=utf-8
set fileencodings=ucs-bom,utf-8,cp936,gb18030,big5,euc-jp,euc-kr,latin1
set termencoding=utf-8
set ambiwidth=double

"" tab和缩进
"" 参考自：http://liuzhijun.iteye.com/blog/1831548
"" 当设置softtabstop大于tabstop，且没有设置expandtab时，例如：softtabstop=12，tabstop=8，那么当输入一个tab（softtabstop=12），最后会变成一个tab（tabstop=8）加4个空格（8+4），输入两个tab（2*softtabstop=24）会变成3个tab（3*tabstop=24），也就是说vim或用tabstop+空格来表示，最终你能看到的空白长度一定是softtabstop*按的tab键次数。
"" 当设置softtabstop小于tabstop，且没有设置expandtab时，例如：softtabstop=4，tabstop=8，那么输入一个tab（softtabstop=4），会变成4个空格（因为不够用一个tabstop表示），输入两个tab会变成一个tab（tabstop=8）。
"" 当设置softtabstop等于tabstop，且没有设置expandtab时，softtabstop与tabstop就没什么区别了。
"" 当设置expandtab，输入一个tab，将被展开成softtabstop值个空格，如果softtabstop=4，那么一个tab就会被替换成4个空格。
"" 自动缩进使用的空白长度
set shiftwidth=4
"" tab的空白长度
set tabstop=4
"" 输入tab的空白长度
set softtabstop=4
set expandtab

"" help language
set helplang=cn,en

"" 搜索时马上匹配 
set incsearch 
"" 搜索时忽略大小写
set ignorecase
"" 搜索高亮
set hls
"" 按F2取消搜索高亮
nmap <F2> :nohls<CR> 

"" 侧栏目录树，依赖NERDTree插件
"" 启动的时候默认开启 NERDTree（au 即 autocmd）
au VimEnter * NERDTree
"" 显示隐藏文件
let NERDTreeShowHidden=1
"" 按F3调出/隐藏 NERDTree
map <F3> :NERDTreeToggle<CR>

"" colorscheme
colo desert

"" backup
set backup
set backupdir=~/vim_backup

"" 显示中文帮助
set helplang=cn

```

（完）






