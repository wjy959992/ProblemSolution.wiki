# VSCode的终端（terminal）在 Mac OS下无法进入anaconda环境的问题

## 问题描述
  在项目开始时，计划采用anaconda管理python环境。但在正常创建环境，并且切换到环境下后，在VScode的终端中输入python，发现python版本时本地的2.7版本。并不是创建的3.9版本。此时在本地的终端，以及pycharm的终端中都是正确的版本。自此判断，问题出在VScode的配置上。

## 解决方法
  为解决此问题，共对VScode的配置做了两处调整。
    1. 下载了python的扩展文件。然后按住shift+command+p，在搜索框中输入Python: Select Interpreter，选择相应的anaconda环境文件。
       参考：[下载python扩展](https://www.cnblogs.com/robots2/p/16046608.html)
    2. 打开VScode的首选项->设置，搜索`terminal.integrated.env.osx`。在settings.json中添加：
       `"terminal.integrated.env.osx": {  
          "PATH": ""   
       }`
       参考：[修改setting.json](https://zhuanlan.zhihu.com/p/342052934)
    3. 重启VScode。