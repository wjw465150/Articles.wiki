对信息加密和解密。这要用到GnuPG软件（简称GPG），它是目前最流行、最好用的加密工具之一。
## 安装
GPG有两种安装方式。可以下载源码，自己编译安装。
```bash
　　./configure
　　make
　　make install
```
也可以安装编译好的二进制包。
```bash
　　# Debian / Ubuntu 环境
　　sudo apt-get install gnupg
　　# Fedora 环境
　　yum install gnupg
```
安装完成后，键入下面的命令：
```bash
　　gpg --help
```
如果屏幕显示GPG的帮助，就表示安装成功。

## 生成密钥
安装成功后，使用gen-ken参数生成自己的密钥。
```bash
　　gpg --gen-key
```
回车以后，会跳出一大段文字：
```
　　gpg (GnuPG) 1.4.12; Copyright (C) 2012 Free Software Foundation, Inc.
　　This is free software: you are free to change and redistribute it.
　　There is NO WARRANTY, to the extent permitted by law.
　　请选择您要使用的密钥种类：
　　　(1) RSA and RSA (default)
　　　(2) DSA and Elgamal
　　　(3) DSA (仅用于签名)　
　　　(4) RSA (仅用于签名)
　　您的选择？
```
第一段是版权声明，然后让用户自己选择加密算法。默认选择第一个选项，表示加密和签名都使用RSA算法。
然后，系统就会问你密钥的长度。
```
　　RSA 密钥长度应在 1024 位与 4096 位之间。
　　您想要用多大的密钥尺寸？(2048)
```
密钥越长越安全，默认是2048位。
接着，设定密钥的有效期。
```
　　请设定这把密钥的有效期限。
　　　0 = 密钥永不过期
　　　<n> = 密钥在 n 天后过期
　　　<n>w = 密钥在 n 周后过期
　　　<n>m = 密钥在 n 月后过期
　　　<n>y = 密钥在 n 年后过期
　　密钥的有效期限是？(0)
```
如果密钥只是个人使用，并且你很确定可以有效保管私钥，建议选择第一个选项，即永不过期。回答完上面三个问题以后，系统让你确认。
```
　　以上正确吗？(y/n)
```
输入y，系统就要求你提供个人信息。
```
　　您需要一个用户标识来辨识您的密钥；本软件会用真实姓名、注释和电子邮件地址组合成用户标识，如下所示：
　　"Heinrich Heine (Der Dichter) <heinrichh@duesseldorf.de>"
　　真实姓名：
　　电子邮件地址：
　　注释：
```
"真实姓名"填入你姓名的英文写法，"电子邮件地址"填入你的邮件地址，"注释"这一栏可以空着。
然后，你的"用户ID"生成了。
```
　　您选定了这个用户标识：
　　　"Ruan YiFeng <yifeng.ruan@gmail.com>"
```
我的"真实姓名"是Ruan YiFeng，"电子邮件地址"是yifeng.ruan@gmail.com，所以我的"用户ID"就是"Ruan YiFeng <yifeng.ruan@gmail.com>"。系统会让你最后确认一次。
　　更改姓名(N)、注释(C)、电子邮件地址(E)或确定(O)/退出(Q)？
输入O表示"确定"。
接着，系统会让你设定一个私钥的密码。这是为了防止误操作，或者系统被侵入时有人擅自动用私钥。
　　您需要一个密码来保护您的私钥：
然后，系统就开始生成密钥了，这时会要求你做一些随机的举动，以生成一个随机数。
　　我们需要生成大量的随机字节。这个时候您可以多做些琐事(像是敲打键盘、移动鼠标、读写硬盘之类的)，这会让随机数字发生器有更好的机会获得足够的熵数。
几分钟以后，系统提示密钥已经生成了。
　　gpg: 密钥 EDDD6D76 被标记为绝对信任
　　公钥和私钥已经生成并经签名。
请注意上面的字符串"EDDD6D76"，这是"用户ID"的Hash字符串，可以用来替代"用户ID"。
这时，最好再生成一张"撤销证书"，以备以后密钥作废时，可以请求外部的公钥服务器撤销你的公钥。
　　gpg --gen-revoke [用户ID]
上面的"用户ID"部分，可以填入你的邮件地址或者Hash字符串（以下同）。
