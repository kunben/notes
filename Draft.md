# 草稿

## 其他

### 解决 Github 无法访问或者访问慢的问题
1. 通过[站长之家-测速工具`https://tool.chinaz.com/speedtest/github.com`](https://tool.chinaz.com/speedtest/github.com)或其他方式寻找最优地址
2. windows 追加至`C:\Windows\System32\drivers\etc\hosts`
mac 追加至`/etc/hosts`
3. 执行命令`ipconfig /flushdns`可刷新dns缓存
4. 及时更新hosts并刷新dns缓存  
- 推荐使用定期切换hosts的软件[SwitchHosts](https://github.com/oldj/SwitchHosts)  
`https://raw.hellogithub.com/hosts`  
`https://hosts.gitcdn.top/hosts.txt`
- [参考链接](https://zhuanlan.zhihu.com/p/1926701409979564218)
5. 或者直接使用软件`FastGithub`

### 实现 Chrome 多版本共存
1. 直接[下载启动器](https://github.com/xiangyuecn/Docs/raw/master/Other/自己制作chrome便携版实现多版本共存_files/GoogleChromePortable.exe) 或者[下载便携包](https://portableapps.com/apps/internet/google_chrome_portable)解压其中的启动器`GoogleChromePortable.exe`
2. 下载chrome离线安装包，[可用链接](https://www.chromedownloads.net/chrome64win-stable/)
3. 新建chrome版本文件夹，复制启动器到该目录，解压离线安装包中的Chrome-bin至`App/Chrome-bin`
- [参考链接](https://github.com/xiangyuecn/Docs/blob/master/Other/%E8%87%AA%E5%B7%B1%E5%88%B6%E4%BD%9Cchrome%E4%BE%BF%E6%90%BA%E7%89%88%E5%AE%9E%E7%8E%B0%E5%A4%9A%E7%89%88%E6%9C%AC%E5%85%B1%E5%AD%98.md)

