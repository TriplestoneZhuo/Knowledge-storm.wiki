***
pyqt学习笔记
> Start Time：2024/4/19
***
# 0. 环境配置
* 使用环境：pycharm-2023 & python-3.7

* **安装操作**：在pycharm中pip pyqt5工具->设置环境变量
<br>参考文档：[PyCharm安装PyQt5及工具（Qt Designer、PyUIC、PyRcc）详细教程来了](https://blog.csdn.net/Python966/article/details/128701424)

* **卸载操作**：直接使用python/pycharm安装包进行卸载即可。
<br>参考文档：
<br>1. [python卸载/重装遇到的问题（以管理员身份卸载python）](https://blog.csdn.net/JingYan_Chan/article/details/126104739?spm=1001.2101.3001.6650.2&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-2-126104739-blog-133798938.235%5Ev43%5Epc_blog_bottom_relevance_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-2-126104739-blog-133798938.235%5Ev43%5Epc_blog_bot****tom_relevance_base1&utm_relevant_index=5)
<br>2. [PyCharm的安装使用和卸载教程](https://zhuanlan.zhihu.com/p/638109041?utm_id=0)
# 1. 问题集锦
* ## pycharm相关问题
1. **创建子文件后，py文件import同级目录下的文件，显示找不到module？**
* 原因：pycharm不会将当前的文件目录加入到自己的source_path中
* 解决办法：右击新加入的文件夹make driectory as —> sources root，将当前工作的文件夹加入到source_path中即可
2. **pycharm虚拟环境打包exe，运行exe显示缺少module？**
* 原因：没有用虚拟环境的pyinstaller
* 解决办法：在当前文件夹下，安装pyinstaller。指令：pip install pyinstaller




