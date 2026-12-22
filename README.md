# mysniffer

基于 **WinPcap** 的局域网网络嗅探 / 抓包工具，使用 **MFC（C++）** 开发，原始工程为 Visual C++ 6.0，后升级到 Visual Studio 2013（v120 工具集）。

## 功能特性

- **网卡枚举**：通过 `pcap_findalldevs` 枚举本机网络接口，在下拉框中切换选择，并实时显示所选接口的 IP 地址与子网掩码。
- **实时抓包**：`pcap_open_live` 打开接口（支持混杂模式），后台线程抓取，可设定抓包数量、停止时间、包长上限。
- **多协议解析**：
  - 以太网帧（源/目的 MAC 地址）
  - ARP / RARP（请求 / 应答）
  - IP → TCP / UDP / ICMP
  - 常见端口识别（FTP、Telnet、SMTP、WHOIS、NetBIOS、DNS 等）与 ICMP 类型识别
- **包列表展示**：以 ListView 表格列出序号、时间、包长、源/目的 IP、源/目的 MAC、协议类型、附加信息。
- **十六进制查看**：选中某个数据包后，下方窗格（ActiveX `CHexEdit` 控件）显示该包的字节内容，支持十六进制 / ASCII、地址显示与 byte / word / dword 数据格式切换。
- **抓包统计**：抓包过程中弹出统计对话框，实时显示已捕获包数、耗时与进度条，到点自动停止。
- **保存 / 回放**：通过 `pcap_dump` 将抓到的包保存为 pcap 格式（`.DAT`）文件，可用 Wireshark 打开；启动时可离线读取并解析文件内容。

## 界面结构

主窗口为 SDI 框架 + `CSplitterWnd` 上下分割视图：

| 区域 | 类 | 说明 |
| ---- | ---- | ---- |
| 顶部工具条 | `CDialogBar`（`CMainFrame`） | 网卡选择下拉框、开始 / 停止按钮、IP / 掩码显示 |
| 上半视图 | `CMyListView`（`CListView`） | 数据包列表 |
| 下半视图 | `CMyDateView`（`CView`） | 十六进制数据查看 |

## 关键技术点

- 抓包线程函数 `Cappacketlivethread` 通过 `CEvent`（`m_eventEnd` / `m_stoptimeup`）实现线程与 UI 之间的同步及停止控制。
- 全局共享结构体 `my_tempstruct m_mystruct` 在抓包线程与界面之间传递句柄、包数据与抓包参数。
- 数据包结构体（`ether_header`、`ip_header`、`tcp_header`、`udp_header`、`icmp_header`、`arp_header`）在 `MyOwnView.h` 中手工定义。
- `StdAfx.h` 中静态链接 `wpcap.lib`、`ws2_32.lib`、`netapi32.lib`、`wsock32.lib`。

## 目录结构

```
mysniffer/
├── mysniffer.cpp/.h        应用类 CMysnifferApp（OLE / 自动化支持）
├── MainFrm.cpp/.h          主框架 CMainFrame（工具条、分割视图、消息分发）
├── MyOwnView.cpp/.h        包列表视图 + 协议解析 + 十六进制视图
├── mypropage.cpp/.h        设置属性页（显示选项 / 抓包参数）
├── DlgStat.cpp/.h          抓包统计对话框（进度、计时）
├── hexedit.cpp/.h          CHexEdit ActiveX 十六进制编辑器包装类
├── MyTooldialog.cpp/.h     工具条对话框（网卡下拉框）
├── mysnifferDoc.cpp/.h     SDI 文档类
├── mysnifferView.cpp/.h    原始视图类（未使用）
├── resource.h / mysniffer.rc  资源定义
├── res/                    图标、RC2 等资源
└── mysniffer.sln / .vcxproj  VS2013 解决方案与工程
```

## 依赖与构建

- **开发环境**：Visual Studio 2013（`PlatformToolset=v120`），MFC 支持（Debug 静态链接 / Release 动态链接）。
- **WinPcap 开发包**：需安装 [WinPcap Developer's Pack (WpdPack)](https://www.winpcap.org/)，将 `pcap.h` 等头文件加入包含目录、`wpcap.lib` 加入库目录。
- **CHexEdit ActiveX 控件**：用于十六进制数据显示（`hexedit.h/.cpp` 为自动生成的 IDispatch 包装类），需注册对应控件。
- **运行时**：目标机器需安装 WinPcap（或 Npcap 的 WinPcap 兼容模式）驱动。

> 注：原工程为 VC++ 6.0（`mysniffer.dsp` / `.dsw`），升级后由 `.sln` / `.vcxproj` 驱动构建。

## 使用方式

1. 启动程序，在顶部下拉框选择要监听的网络接口。
2. 通过「设置」菜单打开属性页，配置抓包数量、停止时间、包长上限、混杂模式及显示格式。
3. 点击「开始」抓包；抓包过程中可点击「停止」或等待达到停止条件。
4. 在上半列表点击某条数据包，下半窗格即显示该包的十六进制内容。
5. 抓到的包可保存为 `.DAT`（pcap 格式）文件，供 Wireshark 等工具分析。
