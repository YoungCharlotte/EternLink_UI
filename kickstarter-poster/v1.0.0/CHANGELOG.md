# Kickstarter Poster v1.0.0

## Release Date
2025-12-01

## Overview
EternLink Kickstarter海报的首个版本，用于展示数字遗产继承解决方案的核心价值主张。

## Features

### 视觉设计
- **配色方案**: "Cyber Security & Trust" (高对比度)
  - 主深色: #0f172a (Slate 900)
  - 浅文本: #f1f5f9 (Slate 100)
  - 强调色青: #06b6d4 (Cyan 500)
  - 强调色绿: #10b981 (Emerald 500)
  - 强调色紫: #8b5cf6 (Violet 500)
  - 强调色红: #f43f5e (Rose 500)

### 主要部分
1. **Hero Section**: 数字遗产安全的核心价值主张
2. **The Crisis**: 单点故障问题的可视化展示
3. **The Solution**: 2-of-3密钥分发机制（甜甜圈图表）
4. **The Protocol**: Dead Man's Switch时间轴
5. **The Economics**: 三档价格对比（柱状图）

### 技术实现
- 使用Tailwind CSS进行响应式布局
- Chart.js实现数据可视化
- 纯CSS实现流程图（无SVG）
- 完全响应式设计，支持移动端和桌面端

## Key Changes

### Chart Configuration
- **机制图表**: 甜甜圈图显示3个密钥的平等重要性
  - 图例位置: 右侧
  - 图例标签字体大小: 12px
  - 颜色框宽度: 10px（优化空间利用）

- **价格对比图表**: 柱状图对比众筹价格vs市场价值
  - 显示三个档位的显著优惠

### Responsive Design
- 移动端图表高度: 250px
- 桌面端图表高度: 350px
- 最大宽度: 600px
- 最大高度: 400px

## Files
- `index.html` - 主HTML文件，包含所有样式和脚本

## Dependencies
- Tailwind CSS (via CDN)
- Chart.js (via CDN)

## Browser Compatibility
- 现代浏览器（Chrome, Firefox, Safari, Edge）
- 移动端浏览器支持
