要让 Debian 客机看到主机的共享文件夹，核心步骤是：**在客机安装 `open-vm-tools`、在 VMware 设置中启用共享、然后在客机手动挂载（如果未自动出现）**。

### 第一步：在客机安装 open-vm-tools

现代 Debian 客机应使用仓库中的 `open-vm-tools`，而不是旧版 VMware Tools ISO。

在客机终端执行：

```bash
sudo apt update
sudo apt install open-vm-tools open-vm-tools-desktop
```

安装后重启客机。`open-vm-tools-desktop` 提供图形界面集成（如显示自适应、剪贴板共享），共享文件夹功能本身由 `open-vm-tools` 提供。

### 第二步：在 VMware 中启用共享文件夹

在主机上的 VMware Workstation 中操作：

1. 选中客机虚拟机，打开 **设置**。
2. 切换到 **选项** 选项卡，点击 **共享文件夹**。
3. 选择 **总是启用**。
4. 点击 **添加**，浏览选择主机上要共享的目录，填写一个共享名称（例如 `share`）。
5. 根据需要勾选 **只读**，然后完成并确定。

### 第三步：在客机中访问共享文件夹

重启客机后，先检查默认挂载点是否已有内容：

```bash
ls /mnt/hgfs
```

如果能看到共享名称对应的目录，直接访问即可。

如果 `/mnt/hgfs` 为空或不存在，手动挂载。Debian 客机内核版本通常高于 4.0，应使用 FUSE 方式：

```bash
sudo mkdir -p /mnt/hgfs
sudo vmhgfs-fuse .host:/ /mnt/hgfs -o allow_other
```

`allow_other` 选项让非 root 用户也能访问共享内容。挂载后再次执行 `ls /mnt/hgfs` 验证。

### 可选：开机自动挂载

如果希望每次启动自动挂载，编辑 `/etc/fstab`，添加一行：

```text
.host:/ /mnt/hgfs fuse.vmhgfs-fuse allow_other,defaults 0 0
```

保存后可用 `sudo mount -a` 测试是否生效。

### 排查要点

如果仍然看不到共享：

* **确认共享已启用**：在 VMware 设置中检查共享文件夹是否勾选了“总是启用”，且共享名称与挂载命令中一致。
* **确认工具已运行**：执行 `systemctl status open-vm-tools` 查看服务是否活跃。
* **权限问题**：挂载时务必加上 `-o allow_other`，否则只有 root 能访问。
* **主机权限**：主机上该目录的权限需允许当前用户读写，虚拟机才能读写。