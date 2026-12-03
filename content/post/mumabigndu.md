---
title: "一句话木马"
date: "2026-11-07"
tags: ["漏洞测试"]
categories: ["实验记录"]
slug: "one-shell-antsword-connect"
---
#  实验环境准备
dvwa靶场，kali，蚁剑
# 实验步骤
1.在kali写入一句话木马并上传到dvwa
![](/img/f69ea2a2a394ba14252c1d28cd64c241.png)
2.打开蚁剑连接该病毒文件
![](/img/b65e0e605e8963a7142bf81b05ee5ac1.png)
3.打开终端执行命令验证
![](/img/e9284b7a5a7497dad0bee17b830dee49.png)
常见命令含义
whoami显示当前命令由哪个用户执行

id显示用户编号、组编号和所属组

hostname显示目标主机名

uname -a显示内核及系统版本

cat /etc/issue查看系统发行版本

pwd显示当前所在目录

