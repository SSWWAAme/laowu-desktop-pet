# 老吴桌宠 Windows 下载

版本 v1.4.3

[下载安装包](https://github.com/SSWWAAme/laowu-desktop-pet/releases/download/v1.4.3/laowu-desktop-pet-1.4.3-windows-online-setup.exe) · [查看 Releases](https://github.com/SSWWAAme/laowu-desktop-pet/releases) · [使用说明](使用说明.txt)

双击安装包，等待安装完成。它会识别系统架构，并在当前用户桌面创建「老吴桌宠」快捷方式。安装完成后，双击桌面快捷方式即可打开桌宠。首次启动默认是橘猫。如果桌宠记住了其他皮肤，右键点击猫，在「皮肤」里选「橘猫」即可。

适用于 Windows 10/11 的 x64 电脑、Windows 10 的 x86 电脑，以及 Windows 10/11 的 ARM64 电脑。电脑已有 WebView2 时直接使用；缺少时，安装包会运行内置的微软引导程序，联网补装。 升级前请从托盘退出旧版。

## 交给豆包工作安装

在豆包电脑版打开「豆包工作」，选择本地电脑并授权操作，然后复制下面这条指令。豆包先核对 Windows 版本和架构，再下载本页的通用安装包，对照 SHA256SUMS.txt 校验后运行。安装完成后，通过当前用户桌面的同名快捷方式启动桌宠。遇到系统安全确认时交给用户处理。

```text
豆包你好，帮我安装 GitHub 上的 SSWWAAme/laowu-desktop-pet 老吴桌宠，按我的电脑系统自动安装，在桌面创建「老吴桌宠」快捷方式，用快捷方式打开桌宠，先用橘猫。
```

## 安装包校验

文件名为 laowu-desktop-pet-1.4.3-windows-online-setup.exe，大小为 10321911 字节。SHA-256 如下。

```text
fc339f9bb39e2a8a366178aef9e00c7f59657e98bc3d1fae0b7ae989d775a0d4
```

安装包未签名。请核对下载来源和文件校验值。