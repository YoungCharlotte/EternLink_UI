# EternLink UI Version Control

EternLink项目UI组件的版本管理仓库。

## 项目结构

```
EternLink_UI/
├── kickstarter-poster/          # Kickstarter海报UI
│   ├── v1.0.0/                  # 版本1.0.0
│   │   ├── index.html           # 主HTML文件
│   │   └── CHANGELOG.md         # 版本更新日志
│   ├── v1.1.0/                  # 版本1.1.0
│   │   ├── index.html           # 主HTML文件
│   │   └── CHANGELOG.md         # 版本更新日志
│   ├── v1.2.0/                  # 版本1.2.0
│   │   ├── index.html           # 主HTML文件
│   │   └── CHANGELOG.md         # 版本更新日志
│   ├── README.md                # 组件说明文档
│   └── VERSION_COMPARISON.md    # 版本对比指南
├── landing-page/                # 产品落地页UI
│   ├── v1.0.0/                  # 版本1.0.0（当前）
│   │   ├── ProductLandingPage.tsx  # React组件文件
│   │   └── CHANGELOG.md         # 版本更新日志
│   └── README.md                # 组件说明文档
├── README.md                    # 项目说明文档
├── VERSION_CONTROL_GUIDE.md    # 版本管理指南
└── LICENSE                      # 许可证
```

## UI组件列表

### 1. Kickstarter Poster
- **当前版本**: v1.2.0 (2025-12-01)
- **用途**: EternLink Kickstarter众筹活动海报
- **技术栈**: HTML, Tailwind CSS, Chart.js
- **特性**:
  - 响应式设计
  - 交互式数据可视化（风险对比图表）
  - 家庭计划3-of-5机制展示
  - AI法律合规Beta路线图（v1.2.0+）
  - 深色主题
  - 无SVG依赖
- **详情**: [组件文档](kickstarter-poster/README.md)

### 2. Product Landing Page
- **当前版本**: v1.0.0 (2025-12-03)
- **用途**: EternLink产品落地页（单页应用）
- **技术栈**: React, TypeScript, Framer Motion
- **特性**:
  - 现代化动画效果
  - 8个完整Section展示
  - 完全响应式设计
  - SVG动画和路径动画
  - 毛玻璃效果和渐变设计
  - 类型安全（TypeScript）
- **详情**: [组件文档](landing-page/README.md)

## 版本管理规范

### 版本号格式
采用语义化版本 (Semantic Versioning): `MAJOR.MINOR.PATCH`

- **MAJOR**: 重大UI重构或不兼容的更改
- **MINOR**: 新增功能或显著的视觉改进
- **PATCH**: 小的修复、样式调整或优化

### 目录结构规范
每个UI组件应遵循以下结构：
```
component-name/
├── v1.0.0/
│   ├── index.html
│   ├── CHANGELOG.md
│   └── [其他资源文件]
├── v1.1.0/
│   └── ...
└── README.md (组件说明)
```

### 更新流程
1. 创建新版本目录 (如 `v1.1.0`)
2. 复制或创建新的文件
3. 更新 `CHANGELOG.md` 记录变更
4. 提交到Git并打标签

## 快速开始

### 查看UI组件
1. 克隆此仓库
2. 导航到对应组件的版本目录
3. 在浏览器中打开 `index.html`

### 示例
```bash
# 查看Kickstarter海报 v1.0.0
cd kickstarter-poster/v1.0.0
# 在浏览器中打开 index.html
```

## 贡献指南

### 添加新UI组件
1. 在根目录创建新的组件文件夹
2. 创建 `v1.0.0` 子目录
3. 添加必要的文件和 `CHANGELOG.md`
4. 更新此 README.md

### 更新现有组件
1. 创建新的版本目录
2. 记录所有变更到 `CHANGELOG.md`
3. 保留旧版本以供参考

## 许可证

参见 [LICENSE](LICENSE) 文件。

## 联系方式

EternLink项目团队
