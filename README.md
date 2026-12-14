# 终末地工业仿真器

离线设计四号谷地和武陵的工厂。自己摆设备、接传送带和气液管道，也可以保留现有产线，让工坊用剩余空间增产，再试卖三天，看每天能赚多少调度券。

**[下载 Windows x64 便携版 · v1.0.0 · 12.4 MiB](https://github.com/ling-124/endfield-industry-simulator-releases/releases/download/v1.0.0/Endfield-Industry-Simulator-v1.0.0-Windows-x64-Portable.zip)**　·　[版本说明](https://github.com/ling-124/endfield-industry-simulator-releases/releases/tag/v1.0.0)　·　[SHA-256 校验文件](https://github.com/ling-124/endfield-industry-simulator-releases/releases/download/v1.0.0/SHA256SUMS.txt)

完整解压 ZIP 到可写目录，双击 **分区工坊.exe**。无需启动游戏或登录。需要 Microsoft Edge WebView2 运行时。

![分区工坊中的武陵城水气联产示例](images/workshop.png)

## 开始设计

| 想做什么 | 在分区工坊里操作 |
| --- | --- |
| 自己画工厂 | 按 **Ctrl + N** 选场地和扩建阶段。按 **B** 铺传送带、**G** 接气液管、**U** 接暗管。 |
| 按矿量和产物规划 | 按 **F6** 填每分钟矿量、选产物。工坊一起安排供电。已有设计可选「保留原线增产」。 |
| 按据点赚调度券 | 按 **F7** 勾选据点和货物，选「持续赚券」。在预览里试卖 72 小时，检查每天收入、满仓和供电。 |
| 保存或打开蓝图 | 按 **Ctrl + S** 保存，按 **Ctrl + O** 导入。选「蓝图 → 示例工程」里的 40 号或 41 号，可直接体验两地的多货物规划。 |

随附 45 份示例工程。01–16 号适用于主工作台，17–45 号适用于分区工坊。想切换工作台，先关闭面板，再按 **F9**。

## 从选品到试卖

规划时会考虑据点补券、单价、留存和交付间隔。对比预估时薪与第三天实际模拟收入，可以看出哪些货物会逐渐积压。

![按勾选的货物对比布局与持续收入](images/earnings.png)

![模拟三天后的逐日调度券、交付情况与供电统计](images/three-days.png)

## 使用提示

- 三个入口共用本地工作区，切换程序前请先退出上一个窗口。更新前请备份「数据」和「蓝图」文件夹。
- 非官方规划工具，按本版内置规则估算，忽略禁建区。极限规划会搜索高产布局，无法保证全局最优。实际收益取决于游戏版本、据点进度和交付条件。
- 此仓库只存放说明和截图。GitHub 自动生成的 **Source code** 压缩包也只包含这些内容。请从上方下载便携版。
