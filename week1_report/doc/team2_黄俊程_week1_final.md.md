# week1 实验报告
## Github仓库地址：https://github.com/ACEtrigger01/G2-huang-juncheng-2025020088



## 1. Ubuntu 系统安装



1. 在 Win11 上装了 VMware Workstation。
2. 新建虚拟机，选择 Ubuntu 20.04 64 位镜像安装。
3. 安装完成，能正常进入桌面（见图 3）。
4. 在 Ubuntu 里装了 VS Code，打开 `~/文档` 目录开始写代码。

桌面截图（Ubuntu 默认的 20.04 Focal Fossa 紫色壁纸，右上角时间 2026/12/2 10:23）：

![Ubuntu 桌面](../img/03_ubuntu_desktop.png)




---

## 2. VSCode 的安装与配置

### 2.1 安装
可以使用系统自带应用商店安装，但不推荐
所以更好的方法如下：
在 Ubuntu 终端中依次执行
```
sudo apt update
```
完成后执行
```
sudo apt install -y wget gpg
```
然后先执行
```
sudo mkdir -p /etc/apt/keyrings
```
再执行
```
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor | sudo tee /etc/apt/keyrings/packages.microsoft.gpg > /dev/null
```
然后设置密钥权限
```
sudo chmod 644 /etc/apt/keyrings/packages.microsoft.gpg
```
完成之后，先检查刚才的密钥是否成功生成
```
ls -lh /etc/apt/keyrings/packages.microsoft.gpg
```
如果能看到文件，再执行下面的命令
```
sudo tee /etc/apt/sources.list.d/vscode.sources > /dev/null <<'EOF'
Types: deb
URIs: https://packages.microsoft.com/repos/code
Suites: stable
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/packages.microsoft.gpg
EOF
```
最后，安装VScode
```
sudo apt install -y code
```
等待下载和安装完成。
随后验证版本
```
code --version
```
之后应该会输出版本号，就可以正常使用了




在 Ubuntu 里装好 VS Code，装了中文语言包（插件有，也有对应编程语言的支持），菜单已经是"文件 / 编辑 / 选择 / 查看 / 转到 / 运行 / 终端 / 帮助"。

### 2.2 打开文件夹

VS Code 里直接打开 `~/文档`，资源管理器里现在有：

```
文档/
├── .vscode/
│   └── launch.json
├── hello          # 编译出来的可执行文件
└── hello.cpp
```

### 2.3 hello.cpp 源码

```cpp
#include<iostream>
using namespace std;
int main(){
    cout<<"Hello World";
    return 0;
}
```

### 2.4 编译与运行

```bash
cd ~/文档
g++ hello.cpp -o hello
./hello
```

终端实际输出（图 2）：

```
acetriggerex@ubuntu:~/文档$ g++ hello.cpp -o hello
acetriggerex@ubuntu:~/文档$ ./hello
Hello Worldacetriggerex@ubuntu:~/文档$
```



![终端编译运行结果](../img/02_terminal_gpp.png)

完整界面（左边资源管理器、中间代码、下边终端，左下角"问题 2"）：

![VS Code 编译运行 hello.cpp](../img/01_vscode_hello.png)





---
## 3 实操遇到的问题与解决方案

### 3.1 双系统安装完全失败
Ubuntu20.04系统没有针对联想拯救者R9000P2025所使用的MT7925网卡的驱动固件，其Linux内核也不支持该网卡，导致根本没法上网（电脑硬件太先进也是问题说是）  
尝试了强行升级内核至6.19并补加驱动固件，但未能解决问题
最终解决方案：改用VMware虚拟机安装系统，使用NAT网络模式解决上网问题，同时购入了外接免驱网卡，或许再次尝试双系统的时候能用

### 3.2 C++代码编译失败
大概是没有装编译器，所以用以下代码补了编译器
```
sudo apt install g++
```









## 附：原始任务书要点（摘录）

1. 双系统安装（Win11 + Ubuntu 20.04）虽然实际上根本没装
2. VSCode 安装与使用
3. Ubuntu 基础配置：git、vim、curl、build-essential
4. Git 基础操作：init / config / add / commit / branch -M main / remote add origin / push -u origin main
5. Markdown 报告规范：`#` 标题、`**加粗**`、代码块；交 `team_xxx_week1_draft.md` 和 `team_xxx_week1_final.md`

