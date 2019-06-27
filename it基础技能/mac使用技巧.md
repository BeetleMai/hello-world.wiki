
## 触控板 

在 系统偏好设置 - 触控板 中，可以找到和设置各种操作的指法。

例如，轻点实现左键单击，双指轻点实现右键单击，三指向上轻扫打开调度中心。

但是，拖动指法不在上述入口设置，而是在 辅助功能 - 鼠标和触控板 - 触控板选项 中，勾选 启用拖移，并选择三指拖移，即可用三指拖移实现拖动。

## 快捷键 

切换应用：cmd - tab 

切换输入法：cmd - 空格 

强制退出（相当于windows任务管理器）：opt - cmd - esc 

完整快捷键请看：https://support.apple.com/zh-cn/HT201236 

## 传数据 

### mac之间复制粘贴

可以使用 隔空投送 快速实现，详见：https://support.apple.com/zh-cn/HT203106 

### mac之间同步

如果是要同步数据，建议使用文件共享 + 文件同步应用实现，文件共享的开关在 系统偏好设置 - 共享 中，文件同步应用可以使用freefilesync。

### 使用移动硬盘或u盘 

移动硬盘或u盘的文件系统建议使用exfat，因为mac和windows都能读写exfat。

不建议使用ntfs，因为mac默认只能读ntfs，而不能写。虽然mac在安装paragon或tuxera等应用后，或者执行若干命令行后可以写ntfs，但对别人的mac你未必能如此做，所以exfat更方便。

## 安装各种东西 

### homebrew

普通应用从app store安装或者从网页下载安装，自不必说。

但有些东西没有打好包，就得从终端安装了，这时候就要用到homebrew了。首先安装homebrew`$ brew install wget`，然后再按照各个东西的文档安装。

homebrew文档： https://brew.sh/index_zh-cn 

### 常用应用 

看图：看图，可从app store安装 

看视频：iina，可从官网下载：https://iina.io/ 

解压缩：the unarchiver，可从app store安装 

文件同步：freefilesync，可从官网下载：https://freefilesync.org/

（完）


