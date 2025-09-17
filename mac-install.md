# 在 macOS 中制作安装程序

## 下载macOS

此方法允许您下载macOS 10.13及更新版本

对于需要特定操作系统版本或无法从 App Store 下载的机器：

* [Command Line Software Update Utility,](#command-line-software-update-utility)
* [Munki's InstallInstallMacOS utility](#munkis-installinstallmacos-utility)

## Command Line Software Update Utility

打开终端窗口，然后复制并粘贴以下命令：

```zsh
softwareupdate --list-full-installers; echo; echo "Please enter version number you wish to download:"; read REPLY; [ -n "$REPLY" ] && softwareupdate --fetch-full-installer --full-installer-version "$REPLY"
```

## Munki's InstallInstallMacOS utility

运行 macOS Monterey 12.3 或更高版本的用户在终端依次执行以下命令：

```zsh
xcode-select --install
```

```zsh
pip3 install xattr
```

```zsh
mkdir -p ~/macOS-installer && cd ~/macOS-installer && curl https://raw.githubusercontent.com/munki/macadmin-scripts/main/installinstallmacos.py > installinstallmacos.py && sudo python3 installinstallmacos.py
```

运行macOS Monterey 12.3以前版本的用户打开终端，复制并粘贴以下命令：

```zsh
mkdir -p ~/macOS-installer && cd ~/macOS-installer && curl https://raw.githubusercontent.com/munki/macadmin-scripts/main/installinstallmacos.py > installinstallmacos.py && sudo python installinstallmacos.py
```





