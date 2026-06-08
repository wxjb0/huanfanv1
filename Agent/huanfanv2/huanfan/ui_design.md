# 粒子幻境 - UI 设计稿

## 1. 整体布局 (ASCII 原型)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  ┌─────────────────┐                                    ┌───────────────┐  │
│  │ 粒子 · 幻境 v1.1│                                    │   ⚙️  ⛶  ❓  │  │
│  │ ● LIVE 60fps    │                                    │  设置 全屏 帮助│  │
│  │ 粒子数: 30,000  │                                    └───────────────┘  │
│  │ 交互: 吸引模式   │                                                       │
│  │ 作者: 奇点回响   │                                                       │
│  └─────────────────┘                                                       │
│                                                                             │
│                                                                             │
│                           ╔═══════════════╗                                 │
│                          ╔╝               ╚╗                                │
│                         ╔╝    3D 粒子      ╚╗                               │
│                        ╔╝      球体         ╚╗                              │
│                       ╔╝                     ╚╗                             │
│                      ╔╝   ○ ○ ○ ○ ○ ○ ○ ○    ╚╗                            │
│                     ╔╝  ○ ○ ○ ○ ○ ○ ○ ○ ○ ○   ╚╗                           │
│                    ╔╝ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○  ╚╗                          │
│                     ╚╗  ○ ○ ○ ○ ○ ○ ○ ○ ○ ○   ╔╝                           │
│                      ╚╗   ○ ○ ○ ○ ○ ○ ○ ○    ╔╝                            │
│                       ╚╗                     ╔╝                             │
│                        ╚╗                   ╔╝                              │
│                         ╚╗                 ╔╝                               │
│                          ╚╗               ╔╝                                │
│                           ╚═══════════════╝                                 │
│                                                                             │
│                        ∘ ∘ ∘ ∘ ∘ ∘ ∘ ∘ ∘ ∘                                 │
│                      ∘ ∘ ∘ 粒子环 ∘ ∘ ∘ ∘ ∘                                │
│                        ∘ ∘ ∘ ∘ ∘ ∘ ∘ ∘ ∘ ∘                                 │
│                                                                             │
│  ✦    ✦        ✦              ✦        ✦     ✦     ✦                      │
│        ✦    ✦        ✦                    ✦       ✦    ✦                   │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐  ▶ 🔊 ──●─ │
│  │ 粒子球  │ │粒子中心 │ │主题切换 │ │动态控制 │ │  音频   │              │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 2. 组件详细设计

### 2.1 信息面板 (左上角)

```
┌─────────────────────────┐
│ 粒子 · 幻境 v1.1        │  ← 标题 (大号白色字体)
│ ● LIVE 60fps            │  ← 实时帧率 (绿色圆点 + 帧数)
│ 粒子数: 30,000          │  ← 当前粒子数量
│ 交互: 吸引模式          │  ← 交互模式
│ 作者: 奇点回响          │  ← 创作者信息
│ 🔗 GitHub               │  ← 链接 (可选)
└─────────────────────────┘

背景: 半透明黑色 (rgba(0,0,0,0.7))
边框: 圆角 8px, 无边框
字体: 系统字体, 主标题 18px, 其他 12px
```

### 2.2 控制面板 (底部)

```
┌─────────────────────────────────────────────────────────────────┐
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │ 粒子球  │ │粒子中心 │ │主题切换 │ │动态控制 │ │  音频   │ │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘ │
└─────────────────────────────────────────────────────────────────┘

按钮样式:
- 背景: 半透明灰色 (rgba(255,255,255,0.1))
- 悬停: 背景变亮 (rgba(255,255,255,0.2))
- 选中: 背景高亮 (rgba(100,200,255,0.3)) + 蓝色边框
- 文字: 白色 14px
- 尺寸: 100px x 40px
- 圆角: 6px
- 间距: 10px

交互:
- 点击"粒子球": 切换粒子球显示/隐藏
- 点击"粒子中心": 相机平滑移动到球心
- 点击"主题切换": 打开主题选择弹窗
- 点击"动态控制": 切换动画播放/暂停
- 点击"音频": 开启/关闭音频响应模式
```

### 2.3 设置菜单 (右上角)

```
┌─────────────────┐
│   ⚙️  ⛶  ❓     │
└─────────────────┘

图标按钮:
- ⚙️ 设置: 打开设置面板
- ⛶ 全屏: 切换全屏模式
- ❓ 帮助: 显示使用说明

悬停效果: 图标变亮 + 背景高亮
```

### 2.4 主题选择弹窗

```
┌─────────────────────────────────────┐
│           选择主题                  │
│                                     │
│   ┌─────┐  ┌─────┐  ┌─────┐       │
│   │ 金  │  │ 蓝  │  │ 紫  │       │
│   │ 色  │  │ 色  │  │ 色  │       │
│   └─────┘  └─────┘  └─────┘       │
│                                     │
│         ┌─────┐                    │
│         │彩虹│                    │
│         └─────┘                    │
│                                     │
│         ┌─────────┐               │
│         │  关闭   │               │
│         └─────────┘               │
└─────────────────────────────────────┘

弹窗样式:
- 背景: 深色半透明 (rgba(20,20,30,0.95))
- 圆角: 12px
- 阴影: 大阴影营造层次感
- 动画: 淡入 + 缩放

主题按钮样式:
- 尺寸: 80px x 80px
- 背景: 对应主题颜色渐变
- 选中: 白色边框 + 发光效果
- 文字: 底部白色标签
```

### 2.5 设置面板

```
┌─────────────────────────────────────┐
│           设置                      │
├─────────────────────────────────────┤
│                                     │
│  粒子数量                           │
│  ─────────●───────── 30,000        │
│                                     │
│  交互力度                           │
│  ────────●─────── 50               │
│                                     │
│  旋转速度                           │
│  ──────────●───── 0.5              │
│                                     │
│  ─────────────────────────────────  │
│                                     │
│  ☑ Bloom 辉光效果                   │
│  ☑ 景深效果                        │
│  ☐ 运动模糊                        │
│  ☐ 自动旋转                        │
│                                     │
│  ─────────────────────────────────  │
│                                     │
│         ┌─────────┐               │
│         │  重置   │               │
│         └─────────┘               │
└─────────────────────────────────────┘

滑块样式:
- 轨道: 灰色细线 (2px)
- 填充: 蓝色渐变
- 滑块: 白色圆形 (16px)
- 标签: 左侧灰色, 右侧白色数值

复选框样式:
- 选中: 蓝色勾选框
- 未选中: 灰色边框
- 文字: 白色 14px
```

### 2.6 帮助弹窗

```
┌─────────────────────────────────────┐
│           使用帮助                  │
├─────────────────────────────────────┤
│                                     │
│  🖱️ 鼠标操作:                       │
│  • 左键拖拽: 旋转场景              │
│  • 右键拖拽: 平移视角              │
│  • 滚轮: 缩放                      │
│  • 左键点击: 与粒子交互            │
│                                     │
│  📱 触摸操作:                       │
│  • 单指拖拽: 旋转场景              │
│  • 双指捏合: 缩放                  │
│  • 触摸: 与粒子交互                │
│                                     │
│  ⌨️ 键盘快捷键:                     │
│  • Space: 暂停/播放                │
│  • R: 重置相机                     │
│  • F: 全屏切换                     │
│  • 1-4: 切换主题                   │
│                                     │
│  ─────────────────────────────────  │
│  粒子幻境 v1.0                     │
│  创作者: 奇点回响                   │
│                                     │
│         ┌─────────┐               │
│         │  关闭   │               │
│         └─────────┘               │
└─────────────────────────────────────┘
```

## 3. 交互状态设计

### 3.1 按钮状态

```
默认状态:     悬停状态:     激活状态:     选中状态:
┌─────┐      ┌─────┐      ┌─────┐      ┌─────┐
│ 文本 │  →   │ 文本 │  →   │ 文本 │      │ 文本 │
└─────┘      └─────┘      └─────┘      └─────┘
灰色背景      亮灰背景      深灰背景      蓝色边框
白色文字      白色文字      白色文字      高亮背景
```

### 3.2 过渡动画

```
- 按钮悬停: 0.2s ease
- 弹窗打开/关闭: 0.3s ease-in-out
- 主题切换: 0.5s ease-in-out (颜色渐变)
- 相机移动: 0.8s cubic-bezier(0.25, 0.1, 0.25, 1)
- 粒子交互: 0.1s (即时响应)
```

## 4. 响应式设计

### 4.1 桌面端 (>= 1280px)

```
┌─────────────────────────────────────────┐
│ 信息面板 (250px)              控制按钮  │
│                                         │
│              3D 粒子效果                │
│              (全屏渲染)                 │
│                                         │
│           控制面板 (居中)                │
└─────────────────────────────────────────┘
```

### 4.2 平板端 (768px - 1279px)

```
┌───────────────────────────────┐
│ 信息面板 (200px)    控制按钮  │
│                               │
│        3D 粒子效果           │
│        (全屏渲染)            │
│                               │
│     控制面板 (居中, 更小)     │
└───────────────────────────────┘
```

### 4.3 移动端 (< 768px)

```
┌─────────────────────┐
│ 粒子 · 幼境    ⚙️   │
│                     │
│   3D 粒子效果       │
│   (全屏渲染)        │
│                     │
│ ┌──┐┌──┐┌──┐┌──┐   │
│ │球││中││主││动│   │
│ └──┘└──┘└──┘└──┘   │
└─────────────────────┘
```

## 5. 颜色规范

### 5.1 默认配色 (金色主题)

```
主色调:
- 主色: #FFA500 (金色)
- 辅色: #FF6600 (橙色)
- 强调: #FFCC00 (亮黄)

界面颜色:
- 背景: #000000 (纯黑)
- 面板背景: rgba(0, 0, 0, 0.7)
- 按钮背景: rgba(255, 255, 255, 0.1)
- 按钮悬停: rgba(255, 255, 255, 0.2)
- 按钮选中: rgba(100, 200, 255, 0.3)

文字颜色:
- 主要文字: #FFFFFF (白色)
- 次要文字: #AAAAAA (灰色)
- 强调文字: #FFA500 (金色)
```

### 5.2 主题颜色对照表

| 主题 | 主色 | 辅色 | 强调色 | 背景 |
|------|------|------|--------|------|
| 金色 | #FFA500 | #FF6600 | #FFCC00 | #000000 |
| 蓝色 | #0066CC | #0099FF | #00CCFF | #000011 |
| 紫色 | #9933CC | #CC66FF | #FF99FF | #110011 |
| 彩虹 | 渐变 | 渐变 | 渐变 | #000000 |

## 6. 图标规范

```
图标库: Material Icons / Heroicons
图标大小: 20px (按钮), 16px (信息面板)
图标颜色: 继承文字颜色
图标间距: 8px (按钮内)
```

## 7. 字体规范

```
字体栈:
- 主字体: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif
- 等宽字体: "SF Mono", "Fira Code", monospace (用于显示数值)

字号:
- 标题: 18px, font-weight: 600
- 正文: 14px, font-weight: 400
- 小字: 12px, font-weight: 400
- 数值: 14px, font-weight: 500, 等宽字体

行高:
- 标题: 1.2
- 正文: 1.5
```

## 8. 动画规范

### 8.1 缓动函数

```
- ease: cubic-bezier(0.25, 0.1, 0.25, 1.0)    // 默认
- ease-in: cubic-bezier(0.42, 0, 1.0, 1.0)    // 进入
- ease-out: cubic-bezier(0, 0, 0.58, 1.0)     // 退出
- ease-in-out: cubic-bezier(0.42, 0, 0.58, 1) // 进出
- bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55) // 弹跳
```

### 8.2 动画时长

```
- 微交互: 150ms (按钮悬停)
- 小动画: 200ms (弹窗打开)
- 中动画: 300ms (主题切换)
- 大动画: 500ms (相机移动)
- 特效动画: 1000ms+ (粒子爆发)
```

## 9. 无障碍设计

### 9.1 键盘导航

```
- Tab: 在可交互元素间移动焦点
- Enter/Space: 激活按钮
- Escape: 关闭弹窗
- Arrow keys: 调节滑块值
```

### 9.2 视觉辅助

```
- 焦点指示器: 2px 蓝色边框
- 高对比度模式: 增强文字对比度
- 减少动画: 尊重 prefers-reduced-motion
```

## 10. 技术实现要点

### 10.1 渲染层

```
- 使用 Three.js 渲染 3D 粒子效果
- Canvas 全屏覆盖, z-index: 0
- 使用 EffectComposer 实现后处理
```

### 10.2 UI 层

```
- HTML/CSS 实现 UI 组件
- 使用 CSS Grid/Flexbox 布局
- z-index: 10 (UI 层在 3D 层之上)
- 使用 pointer-events: none 让 UI 不阻挡 3D 交互
```

### 10.3 事件处理

```
- 3D 交互: 监听 canvas 上的事件
- UI 交互: 监听 UI 元素上的事件
- 使用事件委托优化性能
```

---

## 11. 加载与状态设计

### 11.1 加载动画

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│                                                             │
│                                                             │
│                        ◌ ◌ ◌                                │
│                      ◌     ◌                                │
│                    ◌   ●●●   ◌                              │
│                      ◌     ◌                                │
│                        ◌ ◌ ◌                                │
│                                                             │
│                    粒子幻境 加载中...                         │
│                    ████░░░░░░ 40%                           │
│                                                             │
│                                                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘

加载动画组成:
1. 中央旋转粒子环 (CSS 动画)
2. 项目标题 "粒子幻境"
3. 加载状态文字 "加载中..."
4. 进度条 (可选)

加载动画样式:
- 背景: #000000 (纯黑)
- 粒子环: 白色, 3 个圆点绕圆心旋转
- 标题: 白色 24px, font-weight: 600
- 进度条: 蓝色渐变, 高度 4px, 圆角 2px

加载流程:
1. 显示加载动画
2. 初始化 WebGL 上下文
3. 加载纹理资源
4. 初始化粒子系统
5. 初始化 UI
6. 隐藏加载动画, 显示主界面

加载时间预期:
- 首次加载: 2-3 秒
- 缓存后加载: < 1 秒
```

### 11.2 加载动画实现 (CSS)

```css
/* 加载动画容器 */
.loading-screen {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: #000000;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 9999;
  transition: opacity 0.5s ease-out;
}

.loading-screen.hidden {
  opacity: 0;
  pointer-events: none;
}

/* 旋转粒子环 */
.loading-spinner {
  width: 80px;
  height: 80px;
  position: relative;
  margin-bottom: 24px;
}

.loading-spinner::before,
.loading-spinner::after {
  content: '';
  position: absolute;
  width: 12px;
  height: 12px;
  background: #ffffff;
  border-radius: 50%;
  animation: spin 1.5s infinite ease-in-out;
}

.loading-spinner::before {
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  animation-delay: 0s;
}

.loading-spinner::after {
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  animation-delay: 0.5s;
}

@keyframes spin {
  0%, 100% { transform: translateX(-50%) scale(1); opacity: 1; }
  50% { transform: translateX(-50%) scale(0.5); opacity: 0.5; }
}

/* 加载标题 */
.loading-title {
  font-size: 24px;
  font-weight: 600;
  color: #ffffff;
  margin-bottom: 16px;
}

/* 进度条 */
.loading-progress {
  width: 200px;
  height: 4px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 2px;
  overflow: hidden;
}

.loading-progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #0066ff, #00ccff);
  border-radius: 2px;
  transition: width 0.3s ease-out;
}
```

### 11.3 错误状态

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│                                                             │
│                           ⚠️                                │
│                                                             │
│                    加载失败                                  │
│                                                             │
│            您的浏览器不支持 WebGL                            │
│            请使用 Chrome 或 Firefox 浏览器                    │
│                                                             │
│                                                             │
│                  ┌─────────────┐                           │
│                  │   重试      │                           │
│                  └─────────────┘                           │
│                                                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘

错误类型:
1. WebGL 不支持
2. 纹理加载失败
3. 着色器编译错误
4. 内存不足
5. 网络错误

错误提示样式:
- 图标: 黄色警告图标
- 标题: 白色 18px
- 描述: 灰色 14px
- 重试按钮: 蓝色背景, 白色文字
```

### 11.4 WebGL 检测

```typescript
function checkWebGLSupport(): { supported: boolean; message?: string } {
  try {
    const canvas = document.createElement('canvas');
    const gl = canvas.getContext('webgl2') || canvas.getContext('webgl');
    
    if (!gl) {
      return {
        supported: false,
        message: '您的浏览器不支持 WebGL'
      };
    }
    
    // 检查扩展支持
    const extensions = gl.getSupportedExtensions();
    if (!extensions?.includes('OES_texture_float')) {
      return {
        supported: false,
        message: '您的设备不支持浮点纹理'
      };
    }
    
    // 检查最大纹理尺寸
    const maxTextureSize = gl.getParameter(gl.MAX_TEXTURE_SIZE);
    if (maxTextureSize < 4096) {
      return {
        supported: false,
        message: '您的设备纹理尺寸限制过低'
      };
    }
    
    return { supported: true };
  } catch (e) {
    return {
      supported: false,
      message: 'WebGL 初始化失败'
    };
  }
}
```

### 11.5 Toast 提示

```
成功提示:
┌─────────────────────────────────────┐
│ ✓ 主题已切换到蓝色                  │
└─────────────────────────────────────┘

错误提示:
┌─────────────────────────────────────┐
│ ✗ 音频加载失败,请重试               │
└─────────────────────────────────────┘

信息提示:
┌─────────────────────────────────────┐
│ ℹ️ 按 Space 暂停动画                │
└─────────────────────────────────────┘

警告提示:
┌─────────────────────────────────────┐
│ ⚠️ 粒子数量过多,可能影响性能        │
└─────────────────────────────────────┘

Toast 样式:
- 背景: 深色半透明 (rgba(20, 20, 30, 0.95))
- 圆角: 8px
- 阴影: 0 4px 12px rgba(0, 0, 0, 0.3)
- 图标: 左侧彩色图标 (成功=绿, 错误=红, 信息=蓝, 警告=黄)
- 文字: 白色 14px
- 位置: 屏幕底部中央, 距离底部 24px
- 动画: 从下方滑入, 2 秒后自动消失

Toast 实现:
- 最多显示 3 个 Toast
- 新 Toast 从下方推入
- 自动消失: 2 秒 (成功/信息), 3 秒 (错误/警告)
- 点击可手动关闭
```

### 11.6 Toast 实现代码

```typescript
interface ToastOptions {
  type: 'success' | 'error' | 'info' | 'warning';
  message: string;
  duration?: number;
}

class ToastManager {
  private container: HTMLDivElement;
  private toasts: HTMLDivElement[];
  private maxToasts: number = 3;

  constructor() {
    this.container = document.createElement('div');
    this.container.className = 'toast-container';
    document.body.appendChild(this.container);
    this.toasts = [];
  }

  show(options: ToastOptions): void {
    const toast = document.createElement('div');
    toast.className = `toast toast-${options.type}`;
    toast.innerHTML = `
      <span class="toast-icon">${this.getIcon(options.type)}</span>
      <span class="toast-message">${options.message}</span>
    `;

    // 限制数量
    if (this.toasts.length >= this.maxToasts) {
      const oldest = this.toasts.shift();
      oldest?.remove();
    }

    this.container.appendChild(toast);
    this.toasts.push(toast);

    // 动画
    requestAnimationFrame(() => {
      toast.classList.add('toast-show');
    });

    // 自动消失
    setTimeout(() => {
      toast.classList.remove('toast-show');
      setTimeout(() => {
        toast.remove();
        this.toasts = this.toasts.filter(t => t !== toast);
      }, 300);
    }, options.duration || 2000);
  }

  private getIcon(type: string): string {
    const icons: Record<string, string> = {
      success: '✓',
      error: '✗',
      info: 'ℹ',
      warning: '⚠'
    };
    return icons[type] || 'ℹ';
  }
}
```

### 11.7 空状态

```
当粒子数量为 0 或场景为空时:

┌─────────────────────────────────────────────────────────────┐
│                                                             │
│                                                             │
│                           ✦                                 │
│                                                             │
│                      场景为空                                │
│                                                             │
│              点击下方按钮创建粒子                             │
│                                                             │
│                                                             │
│                  ┌─────────────┐                           │
│                  │  创建粒子   │                           │
│                  └─────────────┘                           │
│                                                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘

空状态样式:
- 图标: 小型粒子图标
- 标题: 白色 18px
- 描述: 灰色 14px
- 操作按钮: 蓝色背景
```

---

## 12. 过渡动画详细设计

### 12.1 页面过渡

```
首次加载:
1. 黑屏 → 加载动画淡入 (0.3s)
2. 加载完成 → 加载动画淡出 (0.5s)
3. 主界面淡入 (0.5s)
4. 粒子从中心扩散出现 (1s)

总计: ~2.3s
```

### 12.2 主题切换动画

```
过渡过程:
1. 当前颜色开始渐变
2. 新颜色逐渐覆盖
3. 粒子颜色平滑过渡
4. UI 元素颜色同步更新

实现方式:
- 使用 Tween.js 插值颜色
- 每帧更新粒子颜色属性
- UI 元素使用 CSS transition

示例代码:
```typescript
function transitionTheme(
  from: ThemeConfig,
  to: ThemeConfig,
  duration: number
): void {
  const start = performance.now();
  
  function animate(time: number) {
    const elapsed = time - start;
    const progress = Math.min(elapsed / duration, 1);
    const eased = easeInOutCubic(progress);
    
    // 插值颜色
    const currentPrimary = from.colors.primary.clone()
      .lerp(to.colors.primary, eased);
    
    // 应用到粒子
    particleSystem.setPrimaryColor(currentPrimary);
    
    if (progress < 1) {
      requestAnimationFrame(animate);
    }
  }
  
  requestAnimationFrame(animate);
}
```

### 12.3 相机动画

```
移动到目标位置:
1. 计算当前相机位置到目标位置的路径
2. 使用贝塞尔曲线生成平滑路径
3. 沿路径插值相机位置
4. 同时更新相机朝向

实现方式:
```typescript
class CameraAnimator {
  private camera: THREE.PerspectiveCamera;
  private tween: TWEEN.Tween | null = null;

  moveTo(
    targetPosition: THREE.Vector3,
    targetLookAt: THREE.Vector3,
    duration: number
  ): void {
    // 取消当前动画
    if (this.tween) {
      this.tween.stop();
    }

    const startPosition = this.camera.position.clone();
    const startLookAt = new THREE.Vector3();
    this.camera.getWorldDirection(startLookAt);

    this.tween = new TWEEN.Tween({
      x: startPosition.x,
      y: startPosition.y,
      z: startPosition.z,
      lx: startLookAt.x,
      ly: startLookAt.y,
      lz: startLookAt.z,
    })
    .to({
      x: targetPosition.x,
      y: targetPosition.y,
      z: targetPosition.z,
      lx: targetLookAt.x,
      ly: targetLookAt.y,
      lz: targetLookAt.z,
    }, duration)
    .easing(TWEEN.Easing.Cubic.InOut)
    .onUpdate((obj) => {
      this.camera.position.set(obj.x, obj.y, obj.z);
      this.camera.lookAt(obj.lx, obj.ly, obj.lz);
    })
    .start();
  }
}
```

### 12.4 粒子出现动画

```
首次出现:
1. 所有粒子从中心点开始
2. 粒子大小从 0 渐变到目标大小
3. 粒子透明度从 0 渐变到 1
4. 粒子沿球面方向扩散

实现方式:
```typescript
function createEntranceAnimation(
  particleSystem: ParticleSystem,
  duration: number
): void {
  const startTime = performance.now();
  
  // 保存初始位置 (中心点)
  const center = new THREE.Vector3(0, 0, 0);
  
  function animate(time: number) {
    const elapsed = time - startTime;
    const progress = Math.min(elapsed / duration, 1);
    const eased = easeOutCubic(progress);
    
    // 更新每个粒子
    for (let i = 0; i < particleSystem.count; i++) {
      // 从中心扩散
      const targetPos = particleSystem.getTargetPosition(i);
      const currentPos = center.clone().lerp(targetPos, eased);
      particleSystem.setPosition(i, currentPos);
      
      // 大小渐变
      const targetSize = particleSystem.getTargetSize(i);
      particleSystem.setSize(i, targetSize * eased);
      
      // 透明度渐变
      particleSystem.setAlpha(i, eased);
    }
    
    if (progress < 1) {
      requestAnimationFrame(animate);
    }
  }
  
  requestAnimationFrame(animate);
}
```

---

## 13. 交互反馈设计

### 13.1 粒子交互反馈

```
触摸/点击反馈:
1. 触摸点产生涟漪效果
2. 周围粒子被吸引/推开
3. 粒子颜色短暂变化 (高亮)
4. 产生粒子拖尾效果

涟漪效果:
- 从触摸点向外扩散的圆环
- 圆环逐渐变大并消失
- 颜色: 白色, 透明度逐渐降低
- 持续时间: 0.5 秒

实现方式:
```typescript
class RippleEffect {
  private ripples: Ripple[];

  addRipple(position: THREE.Vector3): void {
    this.ripples.push({
      position,
      radius: 0,
      maxRadius: 10,
      alpha: 1,
      startTime: performance.now(),
    });
  }

  update(): void {
    const now = performance.now();
    
    this.ripples = this.ripples.filter(ripple => {
      const elapsed = now - ripple.startTime;
      const progress = elapsed / 500; // 0.5 秒
      
      if (progress >= 1) return false;
      
      ripple.radius = ripple.maxRadius * easeOutCubic(progress);
      ripple.alpha = 1 - progress;
      
      return true;
    });
  }

  render(renderer: THREE.WebGLRenderer): void {
    // 渲染涟漪效果
    this.ripples.forEach(ripple => {
      // 创建圆环几何体
      const geometry = new THREE.RingGeometry(
        ripple.radius - 0.1,
        ripple.radius,
        64
      );
      const material = new THREE.MeshBasicMaterial({
        color: 0xffffff,
        transparent: true,
        opacity: ripple.alpha,
        side: THREE.DoubleSide,
      });
      
      const mesh = new THREE.Mesh(geometry, material);
      mesh.position.copy(ripple.position);
      mesh.lookAt(this.camera.position);
      
      this.scene.add(mesh);
      
      // 一帧后移除
      setTimeout(() => {
        this.scene.remove(mesh);
        geometry.dispose();
        material.dispose();
      }, 16);
    });
  }
}
```

### 13.2 按钮交互反馈

```
悬停反馈:
- 背景亮度增加
- 轻微上移 (2px)
- 显示阴影

点击反馈:
- 背景变暗 (按压效果)
- 轻微缩小 (0.98)
- 释放后恢复

选中反馈:
- 背景高亮 (蓝色)
- 边框发光
- 持续高亮状态

实现 CSS:
```css
.button {
  transition: all 0.2s ease;
}

.button:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.button:active {
  transform: translateY(0) scale(0.98);
  background: rgba(255, 255, 255, 0.1);
}

.button.active {
  background: rgba(100, 200, 255, 0.3);
  border: 1px solid rgba(100, 200, 255, 0.5);
  box-shadow: 0 0 12px rgba(100, 200, 255, 0.3);
}
```

### 13.3 滑块交互反馈

```
拖动反馈:
- 滑块跟随手指/鼠标移动
- 填充区域实时更新
- 显示当前数值

悬停反馈:
- 滑块变大
- 轨道变亮

实现:
```css
.slider-track {
  background: rgba(255, 255, 255, 0.2);
  height: 4px;
  border-radius: 2px;
  transition: background 0.2s ease;
}

.slider-track:hover {
  background: rgba(255, 255, 255, 0.3);
}

.slider-thumb {
  width: 16px;
  height: 16px;
  background: #ffffff;
  border-radius: 50%;
  cursor: grab;
  transition: transform 0.2s ease;
}

.slider-thumb:hover {
  transform: scale(1.2);
}

.slider-thumb:active {
  cursor: grabbing;
  transform: scale(1.1);
}

.slider-value {
  font-family: monospace;
  font-size: 14px;
  color: #ffffff;
  min-width: 60px;
  text-align: right;
}
```

---

## 14. 性能优化设计

### 14.1 UI 渲染优化

```
1. 使用 CSS containment
   - 对面板元素使用 contain: layout paint
   - 减少重排范围

2. 使用 will-change
   - 对动画元素添加 will-change: transform opacity
   - 提示浏览器优化

3. 使用 requestAnimationFrame
   - UI 动画使用 RAF 而非 setInterval
   - 与渲染循环同步

4. 使用虚拟滚动
   - 设置面板选项多时使用虚拟滚动
   - 只渲染可见区域

5. 使用 Intersection Observer
   - 延迟加载不可见的 UI 元素
   - 减少初始加载时间
```

### 14.2 事件处理优化

```
1. 使用事件委托
   - 在父容器监听事件
   - 减少事件监听器数量

2. 使用防抖/节流
   - 滑块输入使用防抖 (16ms)
   - 窗口 resize 使用节流 (100ms)

3. 使用 passive 事件
   - touchmove 使用 passive: true
   - 提升滚动性能

4. 使用 pointer events
   - 统一处理鼠标和触摸事件
   - 减少代码重复

实现示例:
```typescript
class EventManager {
  private debouncedHandlers: Map<string, Function>;
  private throttledHandlers: Map<string, Function>;

  constructor() {
    this.debouncedHandlers = new Map();
    this.throttledHandlers = new Map();
  }

  // 防抖
  debounce(key: string, handler: Function, delay: number): void {
    let timeoutId: number;
    this.debouncedHandlers.set(key, (...args: any[]) => {
      clearTimeout(timeoutId);
      timeoutId = window.setTimeout(() => handler(...args), delay);
    });
  }

  // 节流
  throttle(key: string, handler: Function, limit: number): void {
    let inThrottle: boolean;
    this.throttledHandlers.set(key, (...args: any[]) => {
      if (!inThrottle) {
        handler(...args);
        inThrottle = true;
        setTimeout(() => inThrottle = false, limit);
      }
    });
  }
}
```

---

## 15. 国际化设计

### 15.1 语言支持

```
支持语言:
- 简体中文 (zh-CN) - 默认
- English (en)
- 日本語 (ja) - 可选

实现方式:
1. 使用 JSON 文件存储翻译
2. 根据浏览器语言自动选择
3. 支持手动切换语言

翻译文件结构:
```json
{
  "zh-CN": {
    "title": "粒子幻境",
    "controls": {
      "particleSphere": "粒子球",
      "particleCenter": "粒子中心",
      "themeSwitch": "主题切换",
      "dynamicControl": "动态控制",
      "audio": "音频"
    },
    "settings": {
      "particleCount": "粒子数量",
      "interactionForce": "交互力度",
      "rotationSpeed": "旋转速度"
    },
    "help": {
      "mouseControl": "鼠标操作",
      "touchControl": "触摸操作",
      "keyboardShortcuts": "键盘快捷键"
    }
  },
  "en": {
    "title": "Particle Dreamscape",
    "controls": {
      "particleSphere": "Particle Sphere",
      "particleCenter": "Particle Center",
      "themeSwitch": "Theme Switch",
      "dynamicControl": "Dynamic Control",
      "audio": "Audio"
    }
  }
}
```

### 15.2 语言切换 UI

```
┌─────────────────────────────────────┐
│           选择语言                  │
├─────────────────────────────────────┤
│                                     │
│   ┌─────────────────────────────┐  │
│   │  🇨🇳  简体中文               │  │
│   └─────────────────────────────┘  │
│                                     │
│   ┌─────────────────────────────┐  │
│   │  🇺🇸  English               │  │
│   └─────────────────────────────┘  │
│                                     │
│   ┌─────────────────────────────┐  │
│   │  🇯🇵  日本語                │  │
│   └─────────────────────────────┘  │
│                                     │
└─────────────────────────────────────┘

语言切换流程:
1. 点击语言选项
2. 更新 localStorage 存储的语言偏好
3. 重新加载页面或动态更新 UI
4. 显示 Toast 提示 "语言已切换"
```
