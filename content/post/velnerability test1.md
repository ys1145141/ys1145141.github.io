---
title: "漏洞测试模块2"
date: 2026-11-07
tags: ["漏洞测试"]
categories: ["实验记录"]
slug: "metasploit-reverse-connection-test"
---
# 实验对象：kali和Windows
kali作为控制端，Windows作为被控制端，两台虚拟机均采用桥接模式
# 实验步骤：
## 1.在kali中创建实验目录，生成Windows反向连接程序
![](/img/QQ_1796210745042.png)
参数含义：
LHOST:kali控制端的ip，LPORT:kali等待被控端连接的端口，-f exe:生成windows可执行文件，-o payload.exe:制定输出文件名。
## 2.把payload.exe传到windows实验机
![](/img/QQ_1796211172213.png)
windows下载payload.exe
## 3.在kali中启动终端
kali启动监听
![](/img/QQ_1796214375492.png)
# 4.在windows运行被控端
windows双击打开payload.exe,一切正常kali终端中出现Meterpreter session 1 opened
在kali中查看会话，并执行相关验证命令
![](/img/QQ_1796214609103.png)
相关命令指令及含义
• sysinfo：查看目标系统信息。
• getuid：查看当前用户身份。
• pwd、`ls`：查看当前目录和文件。
• screenshot：截取目标桌面。
• show_mount：显示磁盘和挂载信息。
## 5.payload提交微步云沙箱
检测结果如图
![](/img/0308e8dcc6a24176cfd83050e44d3768.png)
![](/img/34d181c6445a557604c40205db69e41a.png)
![](/img/b723c192f8c1c11e3c3ef994dd82675d.png)
