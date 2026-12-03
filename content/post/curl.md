---
title: "curl 命令基础使用"
date: "2026-11-01"
tags: ["curl", "命令行", "网络工具"]
categories: ["实验记录"]
slug: "curl-basic-usage"
---
# 一、实验目的
curl（Client URL）是一款功能强大的命令行工具，用于在客户端与服务器之间传输数据。它支持 HTTP、HTTPS、FTP、SFTP 等 20 多种协议，是开发者进行 API 调试、网络问题排查和自动化脚本编写的核心工具。本次实验练习 curl 的常用命令。
curl 不需要浏览器，在终端就能完成网页访问、接口调试、文件下载等操作，参数灵活，常用来测试接口是否正常、排查网络连接问题。

# 二、常用命令
## 1.发送get请求，获取网页内容
curl https://example.com
![](/img/QQ_1796302434822.png)

## 2.只看响应头
curl -I https://example.com
发送HEAD请求，只返回HTTP响应头，不返回页面内容，可以查看状态码、服务器信息

## 3.同时显示响应头和页面内容
curl -i https://example.com

## 4.跟随重定向
curl -L https://example.com
访问跳转链接是，自动跟随重定向地址

## 5.发送post请求
curl -X POST -d "name=test&age=18" https://example.com

## 6.发送JSON数据
curl -X POST -H "Content-Type: application/json" -d '{"name":"test"}' https://example.com

## 7.下载文件
curl -o test.html https://example.com
-o 可以自定义保存文件名
