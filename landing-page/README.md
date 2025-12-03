# Product Landing Page

EternLink产品落地页React组件。

## 概述

这是一个高品质、现代化的单页应用Landing Page，使用React + Framer Motion构建，展示EternLink数字遗产继承解决方案的核心价值和功能特性。

## 当前版本

**v1.0.0** - 2025-12-03

[查看v1.0.0更新日志](v1.0.0/CHANGELOG.md)

## 核心部分

### 1. Navigation（导航栏）
- Fixed定位，半透明背景
- Logo + 品牌名称渐变色
- Mission / Features / How It Works导航
- Login + Try Demo CTA按钮

### 2. Hero Section（英雄区）
- 左侧：标题、副标题、双CTA
- 右侧：动画盾牌图形（SVG）
- 特效：心跳线、脉冲、光晕呼吸

### 3. Mission Section（使命部分）
- 主题："The Single Point of Failure"
- 3个风险点展示
- 锁图标动画

### 4. Features Section（特性部分）
- 主题："Zero-Knowledge Security"
- 3个核心特性：
  - Client-Side Only
  - On-Chain Traceability
  - No Insider Threat

### 5. Key Distribution Architecture（密钥架构）
- 3个密钥卡片：User / Beneficiary / Platform
- 不同颜色主题区分
- 缩放入场动画

### 6. How It Works（工作流程）
- 4步时间轴：
  - Inactivity Detected
  - Verification Attempts
  - Protocol Activation
  - Asset Restoration
- 交替左右布局
- 渐变时间轴线

### 7. CTA Section（行动号召）
- "Ready to Secure Your Legacy?"
- Get Started Free大号按钮

### 8. Footer（页脚）
- 版权信息和Slogan

## 技术特性

### 框架和库
- **React**: ^18.x.x
- **Framer Motion**: ^10.x.x - 动画库
- **TypeScript**: 类型安全

### 设计系统

**配色方案**：
- Primary Dark: #0a1628
- Secondary Dark: #1a2942
- Primary Light: #C0C8D4
- Accent Green: #3DA288
- Text Muted: #8b96a8

**Typography**：
- H1: text-5xl md:text-6xl
- H2: text-4xl md:text-5xl
- 字重：font-bold / font-semibold

### 动画特性

**Framer Motion动画**：
- 入场动画：opacity + transform
- SVG路径动画：pathLength
- 无限循环：呼吸、脉冲效果

**CSS Transitions**：
- Hover缩放：hover:scale-105
- 阴影效果：hover:shadow-lg
- 颜色过渡：transition-colors

### 响应式设计

**断点**：
- Mobile: < 768px
- Desktop: ≥ 768px

**策略**：
- Grid布局：grid-cols-1 md:grid-cols-2/3
- 文本缩放：text-xl md:text-2xl
- 导航隐藏：hidden md:flex

## 使用方法

### 安装依赖

```bash
npm install framer-motion
```

### 基础用法

```tsx
import ProductLandingPage from './ProductLandingPage';

function App() {
  return (
    <ProductLandingPage
      onTryDemo={() => navigate('/demo')}
      onRegisterBeneficiary={() => navigate('/register-beneficiary')}
      onLogin={() => navigate('/login')}
      onRegister={() => navigate('/register')}
    />
  );
}
```

### Props接口

```typescript
interface ProductLandingPageProps {
  onTryDemo: () => void;
  onRegisterBeneficiary: () => void;
  onLogin: () => void;
  onRegister: () => void;
}
```

## 文件结构

```
landing-page/
└── v1.0.0/
    ├── ProductLandingPage.tsx    # React组件
    ├── CHANGELOG.md               # 版本日志
    └── README.md                  # 本文档
```

## 性能优化

1. **无外部图片**：所有图形使用内联SVG
2. **GPU加速**：使用transform而非top/left
3. **按需动画**：whileInView仅在可见时触发
4. **Viewport Once**：入场动画只播放一次

## 浏览器兼容性

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ⚠️ 需要支持CSS backdrop-filter

## 无障碍性

- 语义化HTML标签
- 键盘导航支持
- 颜色对比度符合WCAG AA标准
- Icon + Text组合提高可读性

## 版本历史

### v1.0.0 (2025-12-03)
- 初始版本发布
- 完整的8个Section
- Framer Motion动画集成
- 完全响应式设计
- TypeScript类型支持

## 已知限制

1. **移动端导航**：未实现汉堡菜单，当前隐藏导航链接
2. **onRegisterBeneficiary**：Props中定义但未使用
3. **i18n**：仅英文版本

## 未来计划

### v1.1.0（计划中）
- 移动端汉堡菜单
- 滚动进度指示器
- 更多微交互动画

### v1.2.0（计划中）
- 多语言支持（中文/英文）
- 暗色/亮色主题切换
- 性能监控埋点

### v2.0.0（长期计划）
- 3D图形效果
- 视频背景选项
- A/B测试支持

## 自定义指南

### 修改配色

在组件中搜索颜色值并替换：
```tsx
// 主品牌色
from-[#3DA288] to-[#2d8a6f]

// 背景色
from-[#0a1628] via-[#1a2942]
```

### 修改动画时长

```tsx
transition={{ duration: 0.6 }}  // 调整此值
```

### 添加新Section

```tsx
<section className="py-20 px-6">
  <div className="max-w-7xl mx-auto">
    {/* 新内容 */}
  </div>
</section>
```

## 设计理念

**核心原则**：
1. 渐进增强：基础体验优先
2. 性能第一：所有动画60fps
3. 用户中心：清晰传达价值
4. 品牌一致性：统一视觉语言

**视觉层次**：
1. Hero Section - 视觉冲击
2. Mission - 建立问题意识
3. Features - 展示解决方案
4. How It Works - 建立信任
5. CTA - 促进转化

## 许可证

参见项目根目录的 [LICENSE](../../LICENSE) 文件。

## 贡献

如需更新此UI组件：
1. 创建新版本目录（如 `v1.1.0`）
2. 更新文件并记录变更到 `CHANGELOG.md`
3. 更新本文档的"当前版本"和"版本历史"部分
