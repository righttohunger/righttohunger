在 Debian + XFCE 下安装虚拟打印机，最直接的方式是安装 **CUPS-PDF** 驱动。它会在系统中创建一个“PDF”打印机，任何程序选择它打印时，都会将文档保存为 PDF 文件，而不是输出到纸张。

### 安装步骤

**1. 安装 CUPS 与 CUPS-PDF 软件包**

在终端中执行：

```bash
sudo apt update
sudo apt install cups cups-pdf
```

注意：在较新的 Debian/Ubuntu 版本中，软件包名可能是 `printer-driver-cups-pdf`，如果上面的命令找不到包，可以尝试：

```bash
sudo apt install printer-driver-cups-pdf
```

**2. 确保 CUPS 服务运行**

```bash
sudo systemctl enable --now cups
```

**3. 将当前用户加入打印管理组（可选，但推荐）**

这样你才能通过网页界面管理打印机：

```bash
sudo usermod -aG lpadmin $USER
```

执行后需要**注销并重新登录**，组权限才会生效。

**4. 验证虚拟打印机是否已创建**

安装完成后，系统通常会自动创建一个名为 **“PDF”** 的打印机队列。可以用以下命令确认：

```bash
lpstat -p PDF
```

如果输出类似 `printer PDF is idle`，说明虚拟打印机已经就绪。

### 如何使用

在任意程序（如 LibreOffice、浏览器、文本编辑器）的打印对话框中，选择名为 **“PDF”** 的打印机，点击打印。生成的 PDF 文件默认会保存在你用户主目录下的 **`~/PDF`** 文件夹中。

### 如果看不到虚拟打印机

可以手动通过 CUPS 网页界面添加：

1. 浏览器访问 `http://localhost:631`。
2. 进入 **Administration** → **Add Printer**。
3. 在设备列表中选择 **CUPS-PDF** 相关的选项，按向导完成添加。

### 补充说明

Debian 官方软件包页面指出，对于桌面用户来说，使用 GTK+ 或 Qt 程序自带的“打印到文件”功能，或者 LibreOffice 的“导出为 PDF”功能，可能比配置 CUPS-PDF 更简单。如果你只是偶尔需要生成 PDF，可以直接用这些内置功能；如果需要系统级的“虚拟打印机”供所有程序调用，再安装 CUPS-PDF。