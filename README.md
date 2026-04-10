# 护眼彩色主题

一个专为长时间编程设计的VS Code主题，平衡了护眼需求与丰富的色彩表现。

## 特色

- **护眼设计**: 柔和的暖灰色背景，减少眼部疲劳
- **丰富色彩**: 鲜艳但不刺眼的颜色搭配
- **冷暖平衡**: 在暖色调和冷色调之间找到完美平衡
- **高可读性**: 优化的对比度，确保代码清晰易读
- **现代美学**: 简洁现代的设计风格

## 颜色方案

### 主色调
- **背景色**: #F8F6F3 (柔和暖灰)
- **前景色**: #2C2C2C (深炭色)
- **主强调**: #FF6B6B (珊瑚红)
- **次强调**: #4ECDC4 (薄荷绿)
- **辅助色**: #A8A4FF (薰衣草紫)

### 语法高亮
- **关键字**: 珊瑚红 (#FF6B6B)
- **字符串**: 薄荷绿 (#4ECDC4)
- **注释**: 薰衣草灰 (#9E9E9E)
- **函数**: 琥珀金 (#FFB347)
- **类名**: 深紫色 (#7C4DFF)
- **数字**: 青绿色 (#26A69A)

## 安装方法

### 方法1: 本地安装
1. 下载主题文件夹
2. 打开VS Code
3. 按 `Ctrl+Shift+P` 打开命令面板
4. 输入 "Extensions: Install from VSIX"
5. 选择打包好的 `.vsix` 文件

### 方法2: 开发模式
1. 将主题文件夹复制到VS Code扩展目录：
   - Windows: `%USERPROFILE%\.vscode\extensions\`
   - macOS: `~/.vscode/extensions/`
   - Linux: `~/.vscode/extensions/`
2. 重启VS Code
3. 在主题选择器中选择 "护眼彩色主题"

## 使用方法

1. 打开VS Code
2. 按 `Ctrl+K Ctrl+T` 打开主题选择器
3. 选择 "护眼彩色主题"

## 自定义

如果你想调整某些颜色，可以在VS Code的设置中添加：

```json
{
  "workbench.colorCustomizations": {
    "[护眼彩色主题]": {
      "editor.background": "#F5F5F5",
      "activityBar.background": "#E0E0E0"
    }
  },
  "editor.tokenColorCustomizations": {
    "[护眼彩色主题]": {
      "comments": "#757575",
      "strings": "#00ACC1"
    }
  }
}
```

## 支持的语言

本主题针对以下语言进行了优化：
- JavaScript/TypeScript
- Python
- Java
- C/C++
- HTML/CSS
- JSON
- Markdown
- 更多...

## 更新日志

### 1.0.0
- 初始版本发布
- 包含完整的浅色主题配色
- 优化了语法高亮显示
- 添加了现代UI元素设计

## 反馈

如果你有任何建议或问题，欢迎通过以下方式联系：
- 提交Issue
- 发送邮件
- 社交媒体

## 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件