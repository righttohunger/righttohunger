在 Debian + Xfce 下安装 GoldenDict，首选通过 APT 包管理器直接安装。需要注意，Debian 官方源中提供的是 **GoldenDict-ng**（社区维护的活跃分支），包名为 `goldendict-ng`；传统的 `goldendict` 包在很多版本中已变成过渡性的空包。

### 推荐方式：APT 直接安装

在终端中执行：

```bash
sudo apt update
sudo apt install goldendict-ng
```

安装完成后，在应用菜单或终端中运行 `goldendict` 即可启动。如果你的 Debian 版本较旧（如 Debian 12），包名可能是 `goldendict-webengine`。

### 备选方式：Flatpak 安装

如果 APT 源中没有可用的包，或者你希望获得更新的版本，可以使用 Flatpak：

```bash
flatpak install flathub io.github.xiaoyifang.goldendict_ng
```

这是 GoldenDict-ng 官方推荐的 Linux 分发方式之一。

### 备选方式：AppImage（免安装）

GoldenDict 也提供 AppImage 格式，下载后赋予可执行权限即可运行，无需安装：

```bash
chmod +x GoldenDict-*.AppImage
./GoldenDict-*.AppImage
```

这种方式适合不想改动系统包管理状态的场景。

### 注意区分包名

Debian 源中同时存在 `goldendict` 和 `goldendict-ng` 两个名字。`goldendict` 在部分版本中只是一个约 8 KB 的过渡包（用于提示用户迁移到新包），实际功能由 `goldendict-ng` 提供。因此直接安装 `goldendict-ng` 是最稳妥的选择。

### 若出现菜单栏显示为方框，通常是因为 GoldenDict-ng 的界面字体配置指向了一个不存在或不支持中文的字体。这与你之前将系统语言改为中文的操作直接相关——系统语言变了，但 GoldenDict-ng 的界面字体配置可能没有同步更新，或者残留了无效的字体设置。

### 最可能的原因：界面字体配置损坏

GoldenDict-ng 的界面字体保存在用户配置文件中。有用户在 Debian 13 上遇到完全相同的问题（所有 UI 文字变成方框），排查后发现 `~/.config/goldendict/config` 文件中的字体设置异常：

```xml
<interfaceFont></interfaceFont>
<interfaceFontSize>1064113744</interfaceFontSize>
```

字体名为空、字号是一个明显错误的值，导致程序无法正确渲染任何文字。将该配置改为一个可用的字体后，问题立即解决。

### 修复步骤

**第一步：检查并修改配置文件**

打开配置文件：

```bash
nano ~/.config/goldendict/config
```

找到 `<interfaceFont>` 和 `<interfaceFontSize>` 这两行。如果字体名为空或字号异常，将其修改为：

```xml
<interfaceFont>Noto Sans CJK SC</interfaceFont>
<interfaceFontSize>10</interfaceFontSize>
```

如果你尚未安装中文字体，先安装：

```bash
sudo apt install fonts-noto-cjk
```

保存后重新启动 GoldenDict-ng，观察菜单栏是否恢复正常。

**第二步：如果配置文件不存在或修改无效，在程序内设置字体**

如果配置文件里没有这两行，或者修改后仍不生效，可以尝试通过程序自身的设置界面调整。但菜单栏都是方框时，你可能无法看清选项文字。此时可以依靠位置记忆操作：打开 GoldenDict-ng，按 `Ctrl+P`（或通过编辑菜单）打开首选项，找到“界面”或“字体”相关设置，手动选择一个支持中文的字体（如 Noto Sans CJK SC），然后重启程序。

**第三步：确认系统已安装可用的中文字体**

```bash
fc-list | grep -i "noto.*cjk\|wqy"
```

如果输出为空，说明中文字体未安装，执行：

```bash
sudo apt install fonts-noto-cjk fonts-wqy-zenhei
```

安装后无需重启系统，重新启动 GoldenDict-ng 即可。

### 补充说明

GitHub 上也有 XFCE 环境下 GoldenDict-ng 菜单图标不显示的 issue，但描述的是图标缺失而非文字变方框。你遇到的“方框”是典型的字体缺失或字体配置无效的表现，优先按上述配置文件修复即可。如果修改配置后问题依旧，可以尝试从源码编译较新版本，有用户反馈新版本解决了 Debian 13 下的显示问题。

### 若出现查词及释义部分字体特别小的处理方法：

问题根源在于 GoldenDict（尤其是 GoldenDict-ng）对高分辨率屏幕的缩放处理存在缺陷：界面字体可以单独调大，但**查询结果（释义正文）的字体大小并未正确跟随系统 DPI 缩放**，导致释义文字停留在“物理像素”级别，在高分屏上显得极小。

### 首选方案：用快捷键直接放大释义字体

GoldenDict-ng 内置了专门控制“文章（释义）字体大小”的快捷键，这是最快、最直接的解决方法，且不影响界面其他部分。

在 GoldenDict 主窗口中，选中或查看任意词条释义时，按下：

*   **`Ctrl` + `+`**：增大释义字体
*   **`Ctrl` + `-`**：减小释义字体
*   **`Ctrl` + `0`**：恢复默认释义字体大小
*   **`Ctrl` + 鼠标滚轮**：同样可以调节释义字体大小

这个操作只改变词典释义区域的文字大小，不会把菜单、工具栏等界面元素一并放大，正好匹配你“界面正常、释义太小”的情况。

### 备选方案：通过环境变量强制 Qt 正确缩放

如果快捷键调节后仍不理想，或者你希望 GoldenDict 整体（包括释义）都按高 DPI 正确缩放，可以设置 Qt 的高 DPI 环境变量。GoldenDict-ng 基于 Qt，而 Qt 应用在 Xfce 下需要手动开启高 DPI 缩放。

在启动 GoldenDict 前，于终端中执行：

```bash
export QT_AUTO_SCREEN_SCALE_FACTOR=1
export QT_ENABLE_HIGHDPI_SCALING=1
goldendict
```

如果希望永久生效，可以将这两行添加到 `~/.profile` 或 `~/.bashrc` 中，然后重新登录。

**注意**：如果你的 Xfce 已经开启了窗口缩放（Window Scaling）或自定义 DPI，同时再设置 Qt 缩放，可能导致**双重缩放**，界面反而过大。此时可以尝试只设置 `QT_SCALE_FACTOR` 为一个较小的值（如 `1.5`），或者配合 `QT_FONT_DPI=96` 使用。

### 为什么不推荐改 GoldenDict 设置里的“界面字体”

你观察到“界面文字大小可以调节到正常”，说明你调整的是 GoldenDict 的**界面字体（Interface Font）** 选项。这个选项只控制菜单、工具栏、对话框等 UI 元素的字体，**不控制词典释义正文的渲染大小**。GoldenDict-ng 的维护者也曾明确表示，查询结果列表的字体调整功能已被移除，设置中的字号变化会影响整个界面而非仅释义部分。

### 补充说明

GoldenDict-ng 在较新版本中修复了界面字体在高 DPI 下偏小的问题（将像素单位改为点单位），但该修复主要针对**界面字体**本身。释义正文的字体大小仍然依赖快捷键或 Qt 缩放来调节。如果你使用的版本较旧，建议更新到较新的 GoldenDict-ng 版本，至少可以确保界面部分在高分屏下表现正常。