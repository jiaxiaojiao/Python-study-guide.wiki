## 安装开发工具

> Pycharm

www.jetbrains.com

### 步骤
1. [下载](#下载)
2. [安装](#安装)
3. [第一个Python项目](#第一个项目)

### 下载

    进入官网，下载最新版Python

### 安装

    选择安装目录
    
    D:\Program Files\JetBrains\

### 第一个项目

    打开Pycharm，选择 Create New Project
    
    选择工程存放目录 D:\PycharmProjects
    
    选择Python解释器地址 C:\Program Files\Python38\python.exe
    
    项目命名： HelloWorld

    创建Python文件： 项目右击 - New - Python File 
    
    命名： hello  系统会自动补充扩展名.py
    
```python
i = "hello world"
print(i)
```

    编译执行：文件内右击/Shift+F10/右上角的Run - Run 'hello'
    
```text
D:\PycharmProjects\HelloWorld\venv\Scripts\python.exe D:/PycharmProjects/HelloWorld/hello.py
10

Process finished with exit code 0
```

### 使用

    查看Python解释器：File - Settings... - Project: HelloWord - Project Interpreter