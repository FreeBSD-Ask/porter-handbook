# 2.1.制作新的 Port

有兴趣制作新的 Port，或升级现有的 Port？太好了！

下面是创建 FreeBSD 新 Port 的一些指导原则。要升级现有的 Port，请先阅读本文，再阅读“升级 Port”一节。

当本文档不够详细时，请参阅 **/usr/ports/Mk/bsd.port.mk**，所有 Port 的 **Makefile** 都会包含它。即使你不每天折腾 **Makefile**，也能从中获益良多。此外，具体问题可以发送到 [FreeBSD Ports 邮件列表](https://lists.freebsd.org/subscription/freebsd-ports)。

> **注意**
>
> 本文档只提及了一部分可以覆盖的变量（`_VAR_`）。大多数（即使不是全部）变量都在 **/usr/ports/Mk/bsd.port.mk** 开头有说明；其余的也应该有。请注意，该文件使用了非标准的制表符设置：Emacs 和 Vim 在加载文件时会识别该设置。加载文件后，[vi(1)](https://man.freebsd.org/cgi/man.cgi?query=vi&sektion=1&format=html) 和 [ex(1)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=1&format=html) 都可以通过输入 `:set tabstop=4` 来使用正确的值。

想从简单的开始？看看[请求的 Port 列表](https://wiki.freebsd.org/WantedPorts)，看看你能否处理其中一个（或多个）。
