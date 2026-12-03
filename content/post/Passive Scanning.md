---
title: "被动扫描：ZoomEye 与子域名收集"
date: 2026-10-30
tags: ["被动扫描", "信息收集", "网络空间测绘"]
categories: ["实验记录"]
slug: "passive-scan-zoomeye-subdomain"
---
# 一、和 ZoomEye 功能类似的搜索引擎
ZoomEye 是知道创宇出品的网络空间搜索引擎，它通过收集全网设备的端口、Banner、证书、服务指纹建立索引，属于被动扫描，不需要主动向目标发包。

同类搜索引擎主要有：

- **Shodan**：国外平台，最早最知名，对 IoT、工控设备覆盖比较全面。
- **FOFA**：白帽汇出品，国内平台，国内资产数据多，支持 title、body、domain 等查询语法。
- **Quake**：奇安信旗下，国内网络空间测绘平台，国内节点较多。
- **Hunter（鹰图）**：奇安信出品，常用于企业资产梳理。
- **Censys**：国外平台，擅长查询 SSL 证书和 HTTPS 资产。
- **Criminal IP**：国外威胁情报平台，查询结果自带漏洞标记。

# 二、ZoomEye 实操搜索
本次实验使用 `site:"example.com"` 查询目标域名相关资产，搜索结果中可以看到对应 IP、开放端口、服务名称、组件版本、地理位置等信息。
![](/img/QQ_1796300746086.png)

# 三、子域名收集方法
子域名收集分为被动收集和主动收集。
## 1、crt.sh（证书透明日志）
打开 `https://crt.sh`，输入主域名，证书 SAN 字段中会记录相关子域名。
## 2、搜索引擎语法
site:example.com -www
## 3、在线平台
可以使用 FOFA、Quake、Hunter、RapidDNS、DNSDumpster 等平台查询。
## 4、kali工具
bash：
subfinder -d example.com
amass enum -passive -d example.com
## 5、主动收集
主动向目标 DNS 服务器发送请求，通过字典爆破枚举子域名，结果更全，但会留下日志。

# 四、实验总结
被动扫描通过第三方数据源获取目标信息，不会直接接触目标，适合前期信息收集。ZoomEye、FOFA、Shodan 等网络空间引擎可以快速定位资产；子域名收集则可以通过证书日志、搜索引擎、工具枚举等方式完成，为后续漏洞测试提供目标范围