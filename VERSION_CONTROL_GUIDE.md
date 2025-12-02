# EternLink UI 版本管理指南

本文档提供EternLink UI项目版本管理的快速参考和最佳实践。

## 快速命令参考

### 添加新UI组件
```bash
# 1. 创建组件目录结构
mkdir -p component-name/v1.0.0

# 2. 添加文件
# - component-name/v1.0.0/index.html
# - component-name/v1.0.0/CHANGELOG.md
# - component-name/README.md

# 3. 提交到Git
git add .
git commit -m "Add [Component Name] v1.0.0"
git tag -a component-name-v1.0.0 -m "Component Name v1.0.0 - Initial release"

# 4. 更新主README.md
# 在UI组件列表中添加新组件信息
```

### 更新现有组件
```bash
# 1. 创建新版本目录
cd component-name
mkdir v1.1.0

# 2. 复制或创建更新后的文件
# 3. 更新 CHANGELOG.md

# 4. 提交更改
git add .
git commit -m "Update [Component Name] to v1.1.0"
git tag -a component-name-v1.1.0 -m "Component Name v1.1.0 - [主要更新说明]"

# 5. 更新组件的README.md中的"当前版本"
```

### 查看版本历史
```bash
# 查看所有标签
git tag -l

# 查看特定组件的标签
git tag -l "kickstarter-poster-*"

# 查看提交历史
git log --oneline --graph --all

# 查看特定版本的详情
git show kickstarter-poster-v1.0.0
```

## 目录结构模板

### 新UI组件结构
```
component-name/
├── v1.0.0/
│   ├── index.html           # 主HTML文件
│   ├── CHANGELOG.md         # 版本变更日志
│   ├── assets/              # (可选) 资源文件
│   │   ├── images/
│   │   ├── styles/
│   │   └── scripts/
│   └── README.md            # (可选) 版本特定说明
├── v1.1.0/                  # 后续版本
│   └── ...
└── README.md                # 组件总体说明
```

## CHANGELOG.md 模板

```markdown
# [Component Name] v1.0.0

## Release Date
YYYY-MM-DD

## Overview
简要描述这个版本的主要内容和用途。

## Features
### 主要功能1
- 功能点1
- 功能点2

### 主要功能2
- 功能点1
- 功能点2

## Key Changes
### 新增
- 新功能或特性

### 改进
- 优化或改进的内容

### 修复
- Bug修复

## Technical Details
- 技术栈
- 依赖项
- 浏览器兼容性

## Files
- 文件列表及说明

## Dependencies
- 外部依赖列表

## Breaking Changes
- 不兼容的更改（如适用）

## Migration Guide
- 从旧版本迁移的指南（如适用）
```

## 组件README.md模板

```markdown
# [Component Name] UI

简要描述组件用途。

## 概述
详细描述。

## 当前版本
**vX.Y.Z** - YYYY-MM-DD

## 核心功能
1. 功能1
2. 功能2

## 技术特性
- 框架和库
- 设计特点
- 配色方案

## 使用方法
本地预览和部署指南。

## 浏览器兼容性
支持的浏览器列表。

## 版本历史
### vX.Y.Z (YYYY-MM-DD)
变更说明

## 未来计划
计划中的功能。
```

## 版本号规范

采用语义化版本 (Semantic Versioning)：`MAJOR.MINOR.PATCH`

### MAJOR版本（X.0.0）
当你做了**不兼容**的API修改或重大重构时增加：
- 完全重新设计UI
- 改变核心架构
- 移除主要功能
- 不兼容的技术栈更换

示例：v1.0.0 → v2.0.0

### MINOR版本（0.X.0）
当你做了**向下兼容**的功能性新增或显著改进时增加：
- 添加新部分或模块
- 显著的视觉改进
- 新的交互功能
- 性能优化

示例：v1.0.0 → v1.1.0

### PATCH版本（0.0.X）
当你做了**向下兼容**的bug修复或小的调整时增加：
- 修复样式bug
- 文本更正
- 小的颜色或间距调整
- 依赖更新

示例：v1.0.0 → v1.0.1

## Git标签命名规范

格式：`component-name-vX.Y.Z`

示例：
- `kickstarter-poster-v1.0.0`
- `landing-page-v2.1.3`
- `dashboard-v1.0.0-beta`

### 预发布版本
使用后缀标识：
- `component-name-v1.0.0-alpha`
- `component-name-v1.0.0-beta`
- `component-name-v1.0.0-rc.1`

## Git提交信息规范

### 格式
```
<type>: <subject>

<body>

<footer>
```

### Type类型
- `feat`: 新功能或新组件
- `fix`: Bug修复
- `docs`: 文档更新
- `style`: 样式调整（不影响功能）
- `refactor`: 代码重构
- `perf`: 性能优化
- `test`: 测试相关
- `chore`: 构建或辅助工具变动

### 示例
```
feat: Add hero section animation to Kickstarter poster

- Implement fade-in animation for hero text
- Add scroll-triggered animations for sections
- Optimize animation performance for mobile

Closes #123
```

## 工作流程示例

### 场景1：创建新的UI组件
```bash
# 步骤1：创建目录
mkdir -p new-component/v1.0.0

# 步骤2：创建文件
# [编写HTML、CHANGELOG.md、README.md]

# 步骤3：更新主README
# [在主README.md中添加组件信息]

# 步骤4：提交
git add .
git commit -m "feat: Add New Component v1.0.0

- Initial implementation
- Responsive design
- Interactive features"

git tag -a new-component-v1.0.0 -m "New Component v1.0.0 - Initial release"

# 步骤5：推送（如需要）
git push origin main
git push origin new-component-v1.0.0
```

### 场景2：更新现有组件（小修复）
```bash
# 步骤1：创建新版本
cd kickstarter-poster
cp -r v1.0.0 v1.0.1

# 步骤2：修改文件
# [在v1.0.1中进行修复]

# 步骤3：更新CHANGELOG
# [在v1.0.1/CHANGELOG.md中记录修复]

# 步骤4：更新组件README
# [更新当前版本号]

# 步骤5：提交
git add .
git commit -m "fix: Correct chart label alignment in Kickstarter poster

Fixed an issue where chart labels were misaligned on mobile devices."

git tag -a kickstarter-poster-v1.0.1 -m "Kickstarter Poster v1.0.1 - Bug fixes"
```

### 场景3：重大更新（新功能）
```bash
# 步骤1：创建新MINOR版本
cd kickstarter-poster
mkdir v1.1.0

# 步骤2：开发新功能
# [添加新功能到v1.1.0/index.html]

# 步骤3：详细记录变更
# [在v1.1.0/CHANGELOG.md中详细说明]

# 步骤4：提交
git add .
git commit -m "feat: Add interactive demo section to Kickstarter poster

- New interactive key distribution simulator
- Enhanced user engagement
- Mobile-optimized interactions"

git tag -a kickstarter-poster-v1.1.0 -m "Kickstarter Poster v1.1.0 - Interactive demo"
```

## 最佳实践

### 1. 保留所有版本
- 永远不要删除旧版本目录
- 保持完整的版本历史
- 便于回滚和参考

### 2. 详细的变更日志
- 每个版本都要有CHANGELOG.md
- 记录所有重要变更
- 包含截图或示例（如适用）

### 3. 语义化版本号
- 严格遵循语义化版本规范
- 让版本号有意义
- 便于理解兼容性

### 4. 有意义的提交信息
- 使用清晰的提交类型
- 详细描述变更内容
- 关联相关issue（如有）

### 5. Git标签
- 每个版本都打标签
- 使用统一的命名规范
- 包含有意义的标签信息

### 6. 文档更新
- 及时更新README
- 保持文档与代码同步
- 提供清晰的使用指南

## 故障排查

### 问题：忘记创建标签
```bash
# 为已有提交创建标签
git tag -a component-name-v1.0.0 <commit-hash> -m "Tag message"
```

### 问题：需要修改最近的提交信息
```bash
git commit --amend -m "New commit message"
```

### 问题：需要删除错误的标签
```bash
# 删除本地标签
git tag -d component-name-v1.0.0

# 删除远程标签（如已推送）
git push origin :refs/tags/component-name-v1.0.0
```

### 问题：需要回退到某个版本
```bash
# 查看特定版本
git checkout kickstarter-poster-v1.0.0

# 创建基于该版本的新分支
git checkout -b fix-from-v1.0.0 kickstarter-poster-v1.0.0
```

## 相关资源

- [语义化版本规范](https://semver.org/lang/zh-CN/)
- [Git标签文档](https://git-scm.com/book/zh/v2/Git-基础-打标签)
- [Conventional Commits](https://www.conventionalcommits.org/zh-hans/)

## 联系方式

如有问题或建议，请联系EternLink项目团队。
