# 科研图表数据提取工具 (Chart Data Extractor)

一个专为科研人员设计的桌面应用程序，用于从图片格式的科研图表中提取数据点，并支持编辑和导出。

## ✨ 功能特性

### 📥 图表导入
- 支持多种图片格式：PNG, JPG, TIFF, BMP, GIF
- 支持PDF文件导入
- 批量导入多张图片
- 拖拽上传功能
- 从剪贴板粘贴图片

### 🔍 数据提取
- **自动识别**：智能识别坐标轴和数据点
- **手动标定**：手动标定坐标轴范围
- **数据点提取**：
  - 点击添加数据点
  - 自动检测散点图、折线图、柱状图数据
  - OCR识别坐标轴标签

### ✏️ 图像编辑
- 基本编辑：裁剪、旋转、缩放
- 标注工具：添加文字、箭头、形状
- 图像增强：去噪、锐化、二值化
- 多图层管理

### 📊 数据管理
- 实时数据表格预览
- 编辑数据点坐标和标签
- 像素坐标与实际数值转换
- 数据平滑处理

### 📤 数据导出
- 多种格式：CSV, Excel, JSON, MATLAB
- 导出选项自定义
- 包含元数据信息

## 🚀 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式运行

```bash
npm run dev
```

### 构建应用

```bash
npm run build
```

## 📖 使用说明

### 1. 导入图表
- 点击工具栏的"导入"按钮
- 或拖拽图片到左侧图表列表区域
- 支持批量导入多张图片

### 2. 标定坐标轴
- 选择工具栏的"标定坐标轴"工具
- 依次点击X轴起点、X轴终点、Y轴起点
- 在右侧面板输入坐标轴的实际数值范围

### 3. 提取数据点
- 选择"添加数据点"工具
- 在图表上点击需要提取的数据点
- 数据点将自动显示在下方的数据表格中

### 4. 编辑数据
- 在数据表格中直接编辑数据点
- 可以修改坐标值、添加标签
- 支持删除不需要的数据点

### 5. 导出数据
- 点击"导出CSV"按钮或从菜单选择导出格式
- 支持CSV, Excel, JSON, MATLAB格式

## 🛠️ 技术栈

- **框架**: Electron + React
- **图像处理**: Fabric.js, OpenCV.js
- **OCR识别**: Tesseract.js
- **数据导出**: SheetJS (xlsx)
- **构建工具**: Webpack, Babel

## 📁 项目结构

```
chart-data-extractor/
├── src/
│   ├── main/                 # Electron主进程
│   │   └── main.js          # 主入口文件
│   ├── renderer/            # 渲染进程 (React应用)
│   │   ├── components/      # React组件
│   │   │   ├── App.jsx
│   │   │   ├── ImageCanvas.jsx
│   │   │   ├── ChartList.jsx
│   │   │   ├── DataTable.jsx
│   │   │   ├── PropertiesPanel.jsx
│   │   │   └── Toolbar.jsx
│   │   ├── hooks/           # 自定义Hooks
│   │   │   └── useChartProcessor.js
│   │   ├── styles/          # CSS样式
│   │   └── index.jsx        # 渲染入口
│   └── assets/              # 静态资源
├── public/                  # 公共资源
├── build/                   # 构建输出
├── package.json
├── webpack.renderer.config.js
└── README.md
```

## 🔧 开发计划

### 已实现功能
- [x] 基础界面框架
- [x] 图片导入和显示
- [x] 数据点手动添加
- [x] 坐标轴手动标定
- [x] 数据表格展示和编辑
- [x] CSV导出功能

### 待开发功能
- [ ] 自动识别算法优化
- [ ] OCR文字识别
- [ ] 图像增强功能
- [ ] 更多导出格式
- [ ] 数据可视化重绘
- [ ] 批量处理功能

## 🤝 贡献指南

欢迎提交Issue和Pull Request！

## 📄 许可证

MIT License

## 👨‍💻 作者

科研图表数据提取工具开发团队

---

如有问题或建议，欢迎联系我们！
