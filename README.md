# JinSongToDo - 跨平台桌面待办事项应用

一款简洁美观的跨平台桌面待办事项管理应用，支持 macOS、Windows、Linux。

## 功能特点

- **任务管理**：添加、编辑、删除、完成任务
- **任务分类**：支持多个任务列表
- **日期管理**：支持设置截止日期
- **任务筛选**：全部 / 进行中 / 已完成
- **文件拖放**：直接将文件拖入窗口创建任务
- **数据导出**：支持导出为 Markdown、Excel、JSON 格式
- **数据导入**：支持从 JSON 文件导入任务
- **系统托盘**：最小化到系统托盘运行
- **窗口置顶**：可将窗口固定在最前端（跨平台支持）
- **主题颜色**：8 种预设主题颜色

## 系统要求

- macOS 10.14+ / Windows 10+ / Linux
- Python 3.8+

## 安装运行

```bash
# 安装依赖
pip install -r requirements.txt

# 运行应用
python main.py
```

## 技术栈

- **框架**：PySide6 (Qt for Python)
- **数据库**：SQLite
- **打包**：PyInstaller

## 项目结构

```
todo-app-mac/
├── main.py              # 程序入口
├── models/              # 数据模型
│   ├── task.py
│   └── database.py
├── views/               # 视图层
│   └── main_window.py
├── controllers/         # 控制器
│   └── task_controller.py
├── utils/               # 工具模块
│   └── theme.py
└── requirements.txt     # 依赖列表
```

## 快捷键

| 快捷键    | 功能       |
| ------ | -------- |
| Ctrl+N | 新建任务     |
| Ctrl+L | 显示/隐藏侧边栏 |
| Ctrl+Q | 退出应用     |

## 版本

- 当前版本：1.0.0
- 跨平台版本（macOS/Windows/Linux）