# reportWeather - Qt 天气预报应用

一款基于 Qt 开发的桌面天气预报应用，支持全国城市天气查询，展示未来 6 天的天气数据。

## 界面预览

<p align="center">
  <img src="screenshots/主界面.png" width="300" alt="主界面"/>
</p>

## 功能特性

- 🌤 实时显示当前城市天气（温度、天气类型、风向、风力、湿度、PM2.5、空气质量）
- 📅 展示未来 6 天天气预报（日期、星期、天气图标、空气质量、风向风力）
- 📈 以折线图直观展示 6 天最高温 / 最低温变化趋势
- 🔍 支持输入城市名称搜索（按回车或点击搜索按钮）
- 🖱 无边框窗口设计，支持鼠标拖拽移动，右键菜单退出

## 开发环境

| 项目 | 版本 |
|------|------|
| Qt | 6.6.2 |
| 编译器 | MinGW 64-bit |
| 开发工具 | Qt Creator |
| 操作系统 | Windows |

## 项目结构

```
reportWeather/
├── main.cpp              # 程序入口
├── widget.h / widget.cpp # 主窗口逻辑
├── widget.ui             # 主窗口 UI 布局
├── day.h / day.cpp       # 天气数据结构体
├── citycodeutils.h/.cpp  # 城市名称转城市编码工具类
├── citycode.json         # 城市编码数据
├── citycode.qrc          # 城市编码资源文件
├── res.qrc               # 图片等资源文件
├── res/
│   └── type/             # 各类天气图标 PNG
├── screenshots/          # 界面截图
└── reportWeather.pro     # Qt 工程文件
```

## 依赖模块

- `QtCore` / `QtGui` / `QtWidgets`
- `QtNetwork` — 网络请求
- `QJsonDocument` / `QJsonObject` / `QJsonArray` — JSON 解析

## 天气数据来源

使用 [易客天气](https://yiketianqi.com) 开放 API（v61 接口）。

> 若需更换账号，修改 `widget.cpp` 中初始化部分的两个字段即可：
> ```cpp
> strUrl = "http://v1.yiketianqi.com/api?unescape=1&version=v9&appid=你的APPID&appsecret=你的APPSecret";
> ```

## 编译运行

1. 使用 Qt Creator 打开 `reportWeather.pro`
2. 选择 `Desktop Qt 6.6.2 MinGW 64-bit` 套件
3. 点击运行（`Ctrl+R`）

## 注意事项

- 免费 API 有每日调用次数限制，超出后需重新注册账号或等次日重置
- 程序启动时自动请求默认城市（深圳）天气数据
