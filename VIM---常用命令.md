命令：
	i当前字符前插入字符
	a当前字符后插入字符
	o/O 下/上一行插字符(会添加一新空行)
	dd 删除行
	x删除单个字符
	p粘贴缓冲区内容(一般是上次删除的或yy复制的)
	yy复制行
	u后退到上一步操作
	hjkl控制光标
	^回到行首
	$到行尾
	Esc从编辑模式回到命令模式
底行命令：
	:开启底行模式
	:w保存 :w filename.xxx另存为
	:q退出 :q!强制退出(如果文件被修改，不想保存需使用此命令)
	:wq或 :x保存退出
	:set nu显示行号
.vimrc文件配置
	.vimrc文件是vim每次启动自动加载的文件，所以可以在里面添加自己喜欢的配置
	文件地址 ~/.vimrc 或 $HOME/.vimrc 如果不存在可以新建
	常用配置：
		syntax on 
		set nu
		set autoindent shiftwidth=4
		set smartindent
		set tabstop=4
		set softtabstop=4 
		解释：
			syntax on "语法高亮
			set nu "显示行号
			set autoindent shiftwidth=4 "自动缩进，宽度为4个字符
			set smartindent "智能对齐
			set tabstop=4 "一个tab是4个字节
			set softtabstop=4 "用空格代替tab
