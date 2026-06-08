# 粒子幻境 (Particle Dreamscape) - 技术文档

> **项目名称**: 粒子幻境 (Particle Dreamscape)  
> **版本**: v1.0  
> **日期**: 2026-05-28

---

## 1. 技术架构

### 1.1 系统架构图

```
┌─────────────────────────────────────────────────────────────┐
│                      用户界面层 (UI Layer)                     │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   控制面板   │  │   信息面板   │  │   设置菜单   │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
├─────────────────────────────────────────────────────────────┤
│                      应用逻辑层 (Application Layer)           │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   场景管理   │  │   交互管理   │  │   状态管理   │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
├─────────────────────────────────────────────────────────────┤
│                      渲染引擎层 (Rendering Engine)            │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  粒子系统   │  │  后处理效果  │  │  相机系统   │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
├─────────────────────────────────────────────────────────────┤
│                      底层图形层 (Graphics Layer)              │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Three.js / WebGL 2.0                    │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 目录结构

```
particle-dreamscape/
├── public/
│   ├── index.html              # 主入口 HTML
│   ├── textures/               # 纹理资源
│   │   ├── particle.png        # 粒子纹理
│   │   └── glow.png           # 发光纹理
│   └── fonts/                  # 字体资源
├── src/
│   ├── main.ts                 # 应用入口
│   ├── core/                   # 核心引擎
│   │   ├── Engine.ts           # 主引擎类
│   │   ├── Scene.ts            # 场景管理
│   │   ├── Camera.ts           # 相机系统
│   │   └── Renderer.ts         # 渲染器
│   ├── particles/              # 粒子系统
│   │   ├── ParticleSystem.ts   # 粒子系统主类
│   │   ├── Particle.ts         # 单个粒子
│   │   ├── SphereEmitter.ts    # 球体发射器
│   │   ├── RingEmitter.ts      # 环形发射器
│   │   └── ParticlePool.ts     # 粒子对象池
│   ├── effects/                # 视觉效果
│   │   ├── PostProcessing.ts   # 后处理管理
│   │   ├── BloomEffect.ts      # 辉光效果
│   │   ├── DOFEffect.ts        # 景深效果
│   │   └── MotionBlur.ts       # 运动模糊
│   ├── interaction/            # 交互系统
│   │   ├── InputManager.ts     # 输入管理器
│   │   ├── TouchHandler.ts     # 触摸处理
│   │   ├── MouseHandler.ts     # 鼠标处理
│   │   └── GestureRecognizer.ts # 手势识别
│   ├── ui/                     # 用户界面
│   │   ├── UIManager.ts        # UI 管理器
│   │   ├── ControlPanel.ts     # 控制面板
│   │   ├── InfoPanel.ts        # 信息面板
│   │   └── SettingsMenu.ts     # 设置菜单
│   ├── utils/                  # 工具函数
│   │   ├── MathUtils.ts        # 数学工具
│   │   ├── ColorUtils.ts       # 颜色工具
│   │   └── PerformanceMonitor.ts # 性能监控
│   └── types/                  # 类型定义
│       ├── index.ts            # 类型导出
│       └── particle.ts         # 粒子类型
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

---

## 2. 核心模块设计

### 2.1 粒子系统 (ParticleSystem)

#### 2.1.1 数据结构

```typescript
// 粒子数据结构 - 使用 SoA (Structure of Arrays) 提升缓存命中率
interface ParticleData {
  // 位置 (x, y, z)
  positions: Float32Array;
  // 速度 (vx, vy, vz)
  velocities: Float32Array;
  // 加速度 (ax, ay, az)
  accelerations: Float32Array;
  // 颜色 (r, g, b, a)
  colors: Float32Array;
  // 大小
  sizes: Float32Array;
  // 生命周期
  lifetimes: Float32Array;
  // 年龄
  ages: Float32Array;
  // 目标位置 (用于返回动画)
  targetPositions: Float32Array;
}

// 粒子配置
interface ParticleConfig {
  count: number;              // 粒子数量
  emitterType: 'sphere' | 'ring' | 'point';
  gravity: number;            // 重力
  friction: number;           // 摩擦力
  returnForce: number;        // 返回力
  returnSpeed: number;        // 返回速度
  interactionRadius: number;  // 交互半径
  interactionForce: number;   // 交互力度
}
```

#### 2.1.2 核心算法

```typescript
class ParticleSystem {
  private config: ParticleConfig;
  private data: ParticleData;
  private geometry: THREE.BufferGeometry;
  private material: THREE.ShaderMaterial;
  private mesh: THREE.Points;

  constructor(config: ParticleConfig) {
    this.config = config;
    this.initData();
    this.initGeometry();
    this.initMaterial();
  }

  // 初始化粒子数据
  private initData(): void {
    const count = this.config.count;
    this.data = {
      positions: new Float32Array(count * 3),
      velocities: new Float32Array(count * 3),
      accelerations: new Float32Array(count * 3),
      colors: new Float32Array(count * 4),
      sizes: new Float32Array(count),
      lifetimes: new Float32Array(count),
      ages: new Float32Array(count),
      targetPositions: new Float32Array(count * 3),
    };
  }

  // 物理更新 - 每帧调用
  update(deltaTime: number, interaction: InteractionData): void {
    const count = this.config.count;
    
    for (let i = 0; i < count; i++) {
      const i3 = i * 3;
      
      // 计算交互力
      const interactionForce = this.calculateInteractionForce(
        i,
        interaction.position,
        interaction.force
      );
      
      // 更新加速度
      this.data.accelerations[i3] = interactionForce.x;
      this.data.accelerations[i3 + 1] = interactionForce.y + this.config.gravity;
      this.data.accelerations[i3 + 2] = interactionForce.z;
      
      // 更新速度 (应用摩擦力)
      this.data.velocities[i3] = 
        (this.data.velocities[i3] + this.data.accelerations[i3] * deltaTime) 
        * this.config.friction;
      this.data.velocities[i3 + 1] = 
        (this.data.velocities[i3 + 1] + this.data.accelerations[i3 + 1] * deltaTime) 
        * this.config.friction;
      this.data.velocities[i3 + 2] = 
        (this.data.velocities[i3 + 2] + this.data.accelerations[i3 + 2] * deltaTime) 
        * this.config.friction;
      
      // 计算返回目标位置的力
      const returnForce = this.calculateReturnForce(i);
      this.data.velocities[i3] += returnForce.x * this.config.returnSpeed;
      this.data.velocities[i3 + 1] += returnForce.y * this.config.returnSpeed;
      this.data.velocities[i3 + 2] += returnForce.z * this.config.returnSpeed;
      
      // 更新位置
      this.data.positions[i3] += this.data.velocities[i3] * deltaTime;
      this.data.positions[i3 + 1] += this.data.velocities[i3 + 1] * deltaTime;
      this.data.positions[i3 + 2] += this.data.velocities[i3 + 2] * deltaTime;
      
      // 更新年龄和生命周期
      this.data.ages[i] += deltaTime;
      if (this.data.ages[i] >= this.data.lifetimes[i]) {
        this.resetParticle(i);
      }
    }
    
    // 更新 GPU 缓冲区
    this.updateGPUBuffers();
  }

  // 计算交互力
  private calculateInteractionForce(
    particleIndex: number,
    interactionPos: THREE.Vector3,
    interactionForce: number
  ): THREE.Vector3 {
    const i3 = particleIndex * 3;
    const particlePos = new THREE.Vector3(
      this.data.positions[i3],
      this.data.positions[i3 + 1],
      this.data.positions[i3 + 2]
    );
    
    const distance = particlePos.distanceTo(interactionPos);
    const radius = this.config.interactionRadius;
    
    if (distance > radius) {
      return new THREE.Vector3(0, 0, 0);
    }
    
    // 力的大小随距离衰减
    const forceMagnitude = (1 - distance / radius) * interactionForce;
    const direction = particlePos.clone().sub(interactionPos).normalize();
    
    return direction.multiplyScalar(forceMagnitude);
  }

  // 计算返回目标位置的力
  private calculateReturnForce(particleIndex: number): THREE.Vector3 {
    const i3 = particleIndex * 3;
    const currentPos = new THREE.Vector3(
      this.data.positions[i3],
      this.data.positions[i3 + 1],
      this.data.positions[i3 + 2]
    );
    const targetPos = new THREE.Vector3(
      this.data.targetPositions[i3],
      this.data.targetPositions[i3 + 1],
      this.data.targetPositions[i3 + 2]
    );
    
    return targetPos.clone().sub(currentPos);
  }

  // 重置粒子
  private resetParticle(index: number): void {
    const i3 = index * 3;
    
    // 根据发射器类型生成新位置
    const newPos = this.generatePosition();
    this.data.positions[i3] = newPos.x;
    this.data.positions[i3 + 1] = newPos.y;
    this.data.positions[i3 + 2] = newPos.z;
    
    // 保存为目标位置
    this.data.targetPositions[i3] = newPos.x;
    this.data.targetPositions[i3 + 1] = newPos.y;
    this.data.targetPositions[i3 + 2] = newPos.z;
    
    // 重置速度
    this.data.velocities[i3] = 0;
    this.data.velocities[i3 + 1] = 0;
    this.data.velocities[i3 + 2] = 0;
    
    // 重置年龄
    this.data.ages[index] = 0;
    this.data.lifetimes[index] = Math.random() * 10 + 5; // 5-15秒
  }

  // 更新 GPU 缓冲区
  private updateGPUBuffers(): void {
    const positionAttr = this.geometry.getAttribute('position');
    positionAttr.array = this.data.positions;
    positionAttr.needsUpdate = true;
    
    const colorAttr = this.geometry.getAttribute('color');
    colorAttr.array = this.data.colors;
    colorAttr.needsUpdate = true;
    
    const sizeAttr = this.geometry.getAttribute('size');
    sizeAttr.array = this.data.sizes;
    sizeAttr.needsUpdate = true;
  }
}
```

### 2.2 着色器 (Shaders)

#### 2.2.1 顶点着色器

```glsl
// vertex.glsl
attribute float size;
attribute vec4 color;
attribute float age;
attribute float lifetime;

uniform float uTime;
uniform float uPixelRatio;

varying vec4 vColor;
varying float vAlpha;

void main() {
  // 计算透明度 (淡入淡出)
  float lifeRatio = age / lifetime;
  vAlpha = sin(lifeRatio * 3.14159); // 正弦曲线淡入淡出
  
  // 传递颜色
  vColor = color;
  
  // 计算裁剪空间位置
  vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
  
  // 大小随距离衰减
  gl_PointSize = size * uPixelRatio * (300.0 / -mvPosition.z);
  
  gl_Position = projectionMatrix * mvPosition;
}
```

#### 2.2.2 片段着色器

```glsl
// fragment.glsl
uniform sampler2D uTexture;
uniform float uTime;

varying vec4 vColor;
varying float vAlpha;

void main() {
  // 采样粒子纹理
  vec4 texColor = texture2D(uTexture, gl_PointCoord);
  
  // 添加发光效果
  float glow = 1.0 - length(gl_PointCoord - 0.5) * 2.0;
  glow = pow(glow, 2.0);
  
  // 混合颜色和纹理
  vec4 finalColor = vColor * texColor;
  finalColor.rgb += glow * 0.3;
  finalColor.a *= vAlpha * glow;
  
  // 输出
  gl_FragColor = finalColor;
}
```

### 2.3 后处理效果

#### 2.3.1 Bloom 辉光效果

```typescript
class BloomEffect {
  private composer: EffectComposer;
  private renderPass: RenderPass;
  private unrealBloomPass: UnrealBloomPass;

  constructor(renderer: THREE.WebGLRenderer, scene: THREE.Scene, camera: THREE.Camera) {
    this.composer = new EffectComposer(renderer);
    
    // 渲染通道
    this.renderPass = new RenderPass(scene, camera);
    this.composer.addPass(this.renderPass);
    
    // 辉光通道
    this.unrealBloomPass = new UnrealBloomPass(
      new THREE.Vector2(window.innerWidth, window.innerHeight),
      1.5,  // 强度
      0.4,  // 半径
      0.85  // 阈值
    );
    this.composer.addPass(this.unrealBloomPass);
  }

  render(): void {
    this.composer.render();
  }

  setIntensity(intensity: number): void {
    this.unrealBloomPass.strength = intensity;
  }

  setRadius(radius: number): void {
    this.unrealBloomPass.radius = radius;
  }

  setThreshold(threshold: number): void {
    this.unrealBloomPass.threshold = threshold;
  }
}
```

#### 2.3.2 景深效果 (DOF)

```typescript
class DOFEffect {
  private composer: EffectComposer;
  private dofPass: BokehPass;

  constructor(renderer: THREE.WebGLRenderer, scene: THREE.Scene, camera: THREE.PerspectiveCamera) {
    this.composer = new EffectComposer(renderer);
    
    const renderPass = new RenderPass(scene, camera);
    this.composer.addPass(renderPass);
    
    this.dofPass = new BokehPass(scene, camera, {
      focus: 50.0,      // 焦点距离
      aperture: 0.025,   // 光圈大小
      maxblur: 0.01,     // 最大模糊量
    });
    this.composer.addPass(this.dofPass);
  }

  setFocus(distance: number): void {
    this.dofPass.uniforms['focus'].value = distance;
  }

  setAperture(aperture: number): void {
    this.dofPass.uniforms['aperture'].value = aperture;
  }
}
```

---

## 3. 交互系统

### 3.1 输入管理器

```typescript
class InputManager {
  private canvas: HTMLCanvasElement;
  private raycaster: THREE.Raycaster;
  private mouse: THREE.Vector2;
  private touchPoints: Map<number, THREE.Vector2>;
  
  // 交互事件回调
  private onInteraction: (data: InteractionData) => void;

  constructor(canvas: HTMLCanvasElement) {
    this.canvas = canvas;
    this.raycaster = new THREE.Raycaster();
    this.mouse = new THREE.Vector2();
    this.touchPoints = new Map();
    
    this.initEventListeners();
  }

  private initEventListeners(): void {
    // 鼠标事件
    this.canvas.addEventListener('mousemove', this.onMouseMove.bind(this));
    this.canvas.addEventListener('mousedown', this.onMouseDown.bind(this));
    this.canvas.addEventListener('mouseup', this.onMouseUp.bind(this));
    this.canvas.addEventListener('wheel', this.onWheel.bind(this));
    
    // 触摸事件
    this.canvas.addEventListener('touchstart', this.onTouchStart.bind(this));
    this.canvas.addEventListener('touchmove', this.onTouchMove.bind(this));
    this.canvas.addEventListener('touchend', this.onTouchEnd.bind(this));
    
    // 键盘事件
    window.addEventListener('keydown', this.onKeyDown.bind(this));
    window.addEventListener('keyup', this.onKeyUp.bind(this));
  }

  private onMouseMove(event: MouseEvent): void {
    this.mouse.x = (event.clientX / window.innerWidth) * 2 - 1;
    this.mouse.y = -(event.clientY / window.innerHeight) * 2 + 1;
    
    if (this.isMouseDown) {
      this.emitInteraction({
        position: this.getWorldPosition(this.mouse),
        force: this.calculateForce(event),
        type: 'drag'
      });
    }
  }

  private onTouchMove(event: TouchEvent): void {
    event.preventDefault();
    
    for (let i = 0; i < event.touches.length; i++) {
      const touch = event.touches[i];
      const touchPos = new THREE.Vector2(
        (touch.clientX / window.innerWidth) * 2 - 1,
        -(touch.clientY / window.innerHeight) * 2 + 1
      );
      
      this.touchPoints.set(touch.identifier, touchPos);
      
      this.emitInteraction({
        position: this.getWorldPosition(touchPos),
        force: this.calculateTouchForce(touch),
        type: 'touch',
        touchId: touch.identifier
      });
    }
  }

  private getWorldPosition(screenPos: THREE.Vector2): THREE.Vector3 {
    this.raycaster.setFromCamera(screenPos, this.camera);
    const intersects = this.raycaster.intersectObject(this.particleMesh);
    
    if (intersects.length > 0) {
      return intersects[0].point;
    }
    
    // 如果没有命中，返回一个深度为10的点
    const direction = this.raycaster.ray.direction;
    return this.raycaster.ray.origin.clone().add(direction.multiplyScalar(10));
  }

  private emitInteraction(data: InteractionData): void {
    if (this.onInteraction) {
      this.onInteraction(data);
    }
  }
}
```

### 3.2 手势识别器

```typescript
class GestureRecognizer {
  private gestures: Map<string, GestureHandler>;
  private history: TouchPoint[];

  constructor() {
    this.gestures = new Map();
    this.history = [];
  }

  recognize(touches: Touch[]): Gesture | null {
    // 记录触摸历史
    this.recordTouchHistory(touches);
    
    // 识别单指手势
    if (touches.length === 1) {
      return this.recognizeSingleFinger(touches[0]);
    }
    
    // 识别双指手势
    if (touches.length === 2) {
      return this.recognizeTwoFinger(touches[0], touches[1]);
    }
    
    return null;
  }

  private recognizeSingleFinger(touch: Touch): Gesture | null {
    const lastPoint = this.history[this.history.length - 2];
    const currentPoint = this.history[this.history.length - 1];
    
    if (!lastPoint || !currentPoint) return null;
    
    const distance = this.calculateDistance(lastPoint, currentPoint);
    const velocity = distance / (currentPoint.timestamp - lastPoint.timestamp);
    
    // 检测快速滑动
    if (velocity > 1000) {
      const direction = this.calculateDirection(lastPoint, currentPoint);
      return {
        type: 'swipe',
        direction,
        velocity
      };
    }
    
    // 检测长按
    const holdDuration = Date.now() - this.history[0].timestamp;
    if (holdDuration > 500 && distance < 10) {
      return {
        type: 'hold',
        duration: holdDuration
      };
    }
    
    return null;
  }

  private recognizeTwoFinger(touch1: Touch, touch2: Touch): Gesture | null {
    const currentDistance = Math.hypot(
      touch1.clientX - touch2.clientX,
      touch1.clientY - touch2.clientY
    );
    
    const lastDistance = this.getLastTwoFingerDistance();
    
    if (lastDistance === null) return null;
    
    const scale = currentDistance / lastDistance;
    
    // 检测缩放
    if (Math.abs(scale - 1) > 0.1) {
      return {
        type: 'pinch',
        scale
      };
    }
    
    return null;
  }
}
```

---

## 4. 性能优化

### 4.1 渲染优化

#### 4.1.1 实例化渲染 (Instanced Rendering)

```typescript
// 使用 InstancedBufferGeometry 渲染大量粒子
class InstancedParticleSystem {
  private geometry: THREE.InstancedBufferGeometry;
  private mesh: THREE.InstancedMesh;

  constructor(count: number) {
    // 创建基础几何体 (一个小平面)
    const baseGeometry = new THREE.PlaneGeometry(1, 1);
    this.geometry = new THREE.InstancedBufferGeometry();
    this.geometry.index = baseGeometry.index;
    this.geometry.attributes = baseGeometry.attributes;
    
    // 添加实例属性
    const positions = new Float32Array(count * 3);
    const colors = new Float32Array(count * 4);
    const sizes = new Float32Array(count);
    
    this.geometry.setAttribute('instancePosition', 
      new THREE.InstancedBufferAttribute(positions, 3));
    this.geometry.setAttribute('instanceColor', 
      new THREE.InstancedBufferAttribute(colors, 4));
    this.geometry.setAttribute('instanceSize', 
      new THREE.InstancedBufferAttribute(sizes, 1));
    
    // 创建材质
    const material = new THREE.ShaderMaterial({
      vertexShader: instancedVertexShader,
      fragmentShader: instancedFragmentShader,
      uniforms: {
        uTexture: { value: particleTexture },
        uPixelRatio: { value: window.devicePixelRatio }
      },
      transparent: true,
      blending: THREE.AdditiveBlending,
      depthWrite: false,
    });
    
    this.mesh = new THREE.InstancedMesh(this.geometry, material, count);
  }

  update(particleData: ParticleData): void {
    const positionAttr = this.geometry.getAttribute('instancePosition');
    positionAttr.array = particleData.positions;
    positionAttr.needsUpdate = true;
    
    const colorAttr = this.geometry.getAttribute('instanceColor');
    colorAttr.array = particleData.colors;
    colorAttr.needsUpdate = true;
    
    const sizeAttr = this.geometry.getAttribute('instanceSize');
    sizeAttr.array = particleData.sizes;
    sizeAttr.needsUpdate = true;
  }
}
```

#### 4.1.2 对象池 (Object Pool)

```typescript
class ParticlePool {
  private pool: Particle[];
  private active: Set<Particle>;
  private maxSize: number;

  constructor(maxSize: number) {
    this.maxSize = maxSize;
    this.pool = [];
    this.active = new Set();
    
    // 预分配对象
    for (let i = 0; i < maxSize; i++) {
      this.pool.push(new Particle());
    }
  }

  acquire(): Particle | null {
    if (this.pool.length === 0) {
      return null;
    }
    
    const particle = this.pool.pop()!;
    this.active.add(particle);
    return particle;
  }

  release(particle: Particle): void {
    if (this.active.has(particle)) {
      this.active.delete(particle);
      particle.reset();
      this.pool.push(particle);
    }
  }

  releaseAll(): void {
    for (const particle of this.active) {
      particle.reset();
      this.pool.push(particle);
    }
    this.active.clear();
  }
}
```

### 4.2 内存优化

#### 4.2.1 数据结构优化

```typescript
// 使用 SoA (Structure of Arrays) 替代 AoS (Array of Structures)
// 这样可以提升 CPU 缓存命中率

// ❌ AoS - 缓存不友好
interface ParticleAoS {
  position: { x: number; y: number; z: number };
  velocity: { x: number; y: number; z: number };
  color: { r: number; g: number; b: number; a: number };
  size: number;
}

// ✅ SoA - 缓存友好
interface ParticleSoA {
  positions: Float32Array;  // [x0, y0, z0, x1, y1, z1, ...]
  velocities: Float32Array;
  colors: Float32Array;
  sizes: Float32Array;
}
```

#### 4.2.2 内存预分配

```typescript
class MemoryManager {
  private buffers: Map<string, ArrayBuffer>;

  constructor() {
    this.buffers = new Map();
  }

  // 预分配大块内存
  preallocate(name: string, size: number): Float32Array {
    if (this.buffers.has(name)) {
      return new Float32Array(this.buffers.get(name)!);
    }
    
    const buffer = new ArrayBuffer(size * 4); // Float32 = 4 bytes
    this.buffers.set(name, buffer);
    return new Float32Array(buffer);
  }

  // 重用内存
  reuse(name: string): Float32Array | null {
    const buffer = this.buffers.get(name);
    if (buffer) {
      return new Float32Array(buffer);
    }
    return null;
  }
}
```

### 4.3 计算优化

#### 4.3.1 Web Worker 并行计算

```typescript
// main.ts
class ParticleWorkerManager {
  private worker: Worker;
  private particleData: ParticleData;
  private isProcessing: boolean;

  constructor() {
    this.worker = new Worker(new URL('./particleWorker.ts', import.meta.url));
    this.isProcessing = false;
    
    this.worker.onmessage = (event) => {
      this.handleWorkerMessage(event.data);
    };
  }

  update(deltaTime: number, interaction: InteractionData): void {
    if (this.isProcessing) return;
    
    this.isProcessing = true;
    
    // 发送数据到 Worker
    this.worker.postMessage({
      type: 'update',
      data: {
        positions: this.particleData.positions.buffer,
        velocities: this.particleData.velocities.buffer,
        accelerations: this.particleData.accelerations.buffer,
        deltaTime,
        interaction
      }
    }, [
      this.particleData.positions.buffer,
      this.particleData.velocities.buffer,
      this.particleData.accelerations.buffer
    ]);
  }

  private handleWorkerMessage(data: any): void {
    if (data.type === 'updated') {
      // 更新渲染数据
      this.particleData.positions = new Float32Array(data.positions);
      this.particleData.velocities = new Float32Array(data.velocities);
      this.isProcessing = false;
    }
  }
}

// particleWorker.ts
self.onmessage = (event) => {
  const { type, data } = event.data;
  
  if (type === 'update') {
    const positions = new Float32Array(data.positions);
    const velocities = new Float32Array(data.velocities);
    const accelerations = new Float32Array(data.accelerations);
    
    // 执行物理计算
    const count = positions.length / 3;
    for (let i = 0; i < count; i++) {
      // ... 物理更新逻辑
    }
    
    // 发送结果回主线程
    self.postMessage({
      type: 'updated',
      positions: positions.buffer,
      velocities: velocities.buffer
    }, [
      positions.buffer,
      velocities.buffer
    ]);
  }
};
```

#### 4.3.2 SIMD 优化 (未来)

```typescript
// 使用 SIMD 指令加速向量运算
// 需要浏览器支持 SIMD (Chrome 91+)

// 4个粒子并行计算
function updatePositionsSIMD(
  positions: Float32Array,
  velocities: Float32Array,
  deltaTime: number
): void {
  const count = positions.length / 3;
  const simdCount = Math.floor(count / 4) * 4;
  
  for (let i = 0; i < simdCount; i += 4) {
    // 加载4个粒子的位置
    const px = SIMD.float32x4.load(positions, i * 3);
    const py = SIMD.float32x4.load(positions, i * 3 + 1);
    const pz = SIMD.float32x4.load(positions, i * 3 + 2);
    
    // 加载4个粒子的速度
    const vx = SIMD.float32x4.load(velocities, i * 3);
    const vy = SIMD.float32x4.load(velocities, i * 3 + 1);
    const vz = SIMD.float32x4.load(velocities, i * 3 + 2);
    
    // 并行更新位置
    const dt = SIMD.float32x4.splat(deltaTime);
    const newPos_x = SIMD.float32x4.add(px, SIMD.float32x4.mul(vx, dt));
    const newPos_y = SIMD.float32x4.add(py, SIMD.float32x4.mul(vy, dt));
    const newPos_z = SIMD.float32x4.add(pz, SIMD.float32x4.mul(vz, dt));
    
    // 存储结果
    SIMD.float32x4.store(positions, i * 3, newPos_x);
    SIMD.float32x4.store(positions, i * 3 + 1, newPos_y);
    SIMD.float32x4.store(positions, i * 3 + 2, newPos_z);
  }
}
```

---

## 5. 相机系统

### 5.1 轨道相机

```typescript
class OrbitalCamera {
  private camera: THREE.PerspectiveCamera;
  private controls: OrbitControls;
  private target: THREE.Vector3;
  
  // 相机参数
  private radius: number;
  private theta: number;  // 水平角度
  private phi: number;    // 垂直角度
  private minRadius: number;
  private maxRadius: number;
  private minPhi: number;
  private maxPhi: number;

  constructor(aspect: number) {
    this.camera = new THREE.PerspectiveCamera(60, aspect, 0.1, 1000);
    this.target = new THREE.Vector3(0, 0, 0);
    
    this.radius = 50;
    this.theta = 0;
    this.phi = Math.PI / 4;
    this.minRadius = 10;
    this.maxRadius = 200;
    this.minPhi = 0.1;
    this.maxPhi = Math.PI - 0.1;
    
    this.updateCameraPosition();
  }

  // 旋转
  rotate(deltaTheta: number, deltaPhi: number): void {
    this.theta += deltaTheta;
    this.phi = Math.max(this.minPhi, Math.min(this.maxPhi, this.phi + deltaPhi));
    this.updateCameraPosition();
  }

  // 缩放
  zoom(deltaRadius: number): void {
    this.radius = Math.max(this.minRadius, Math.min(this.maxRadius, this.radius + deltaRadius));
    this.updateCameraPosition();
  }

  // 更新相机位置
  private updateCameraPosition(): void {
    this.camera.position.x = this.target.x + this.radius * Math.sin(this.phi) * Math.cos(this.theta);
    this.camera.position.y = this.target.y + this.radius * Math.cos(this.phi);
    this.camera.position.z = this.target.z + this.radius * Math.sin(this.phi) * Math.sin(this.theta);
    
    this.camera.lookAt(this.target);
  }

  // 自动旋转
  autoRotate(speed: number): void {
    this.rotate(speed * 0.001, 0);
  }

  // 平滑过渡到目标位置
  animateTo(targetRadius: number, targetTheta: number, targetPhi: number, duration: number): void {
    // 使用 Tween.js 实现平滑过渡
    const tween = new TWEEN.Tween({
      radius: this.radius,
      theta: this.theta,
      phi: this.phi
    })
    .to({
      radius: targetRadius,
      theta: targetTheta,
      phi: targetPhi
    }, duration)
    .easing(TWEEN.Easing.Cubic.InOut)
    .onUpdate((obj) => {
      this.radius = obj.radius;
      this.theta = obj.theta;
      this.phi = obj.phi;
      this.updateCameraPosition();
    })
    .start();
  }
}
```

---

## 6. 状态管理

### 6.1 应用状态

```typescript
interface AppState {
  // 粒子系统状态
  particleCount: number;
  emitterType: 'sphere' | 'ring' | 'point';
  
  // 视觉效果状态
  bloomIntensity: number;
  dofEnabled: boolean;
  dofFocus: number;
  motionBlurEnabled: boolean;
  
  // 交互状态
  interactionMode: 'attract' | 'repel' | 'flow';
  interactionForce: number;
  interactionRadius: number;
  
  // 相机状态
  autoRotate: boolean;
  autoRotateSpeed: number;
  
  // UI 状态
  showUI: boolean;
  showStats: boolean;
  fullscreen: boolean;
  
  // 主题
  currentTheme: 'gold' | 'blue' | 'purple' | 'rainbow';
}

class StateManager {
  private state: AppState;
  private listeners: Map<string, Set<(state: AppState) => void>>;

  constructor() {
    this.state = this.getDefaultState();
    this.listeners = new Map();
  }

  getState(): AppState {
    return { ...this.state };
  }

  setState(partial: Partial<AppState>): void {
    const prevState = { ...this.state };
    this.state = { ...this.state, ...partial };
    
    // 通知所有监听器
    this.notifyListeners(prevState, this.state);
  }

  subscribe(key: string, callback: (state: AppState) => void): () => void {
    if (!this.listeners.has(key)) {
      this.listeners.set(key, new Set());
    }
    this.listeners.get(key)!.add(callback);
    
    // 返回取消订阅函数
    return () => {
      this.listeners.get(key)?.delete(callback);
    };
  }

  private notifyListeners(prevState: AppState, newState: AppState): void {
    for (const [key, callbacks] of this.listeners) {
      if (prevState[key as keyof AppState] !== newState[key as keyof AppState]) {
        for (const callback of callbacks) {
          callback(newState);
        }
      }
    }
  }

  private getDefaultState(): AppState {
    return {
      particleCount: 30000,
      emitterType: 'sphere',
      bloomIntensity: 1.5,
      dofEnabled: false,
      dofFocus: 50,
      motionBlurEnabled: false,
      interactionMode: 'attract',
      interactionForce: 50,
      interactionRadius: 20,
      autoRotate: true,
      autoRotateSpeed: 0.5,
      showUI: true,
      showStats: false,
      fullscreen: false,
      currentTheme: 'gold',
    };
  }
}
```

---

## 7. 主题系统

### 7.1 颜色配置

```typescript
interface ThemeConfig {
  name: string;
  colors: {
    primary: THREE.Color;
    secondary: THREE.Color;
    accent: THREE.Color;
    background: THREE.Color;
    particles: {
      sphere: THREE.Color[];
      ring: THREE.Color[];
      background: THREE.Color[];
    };
  };
  bloom: {
    intensity: number;
    threshold: number;
  };
}

const themes: Record<string, ThemeConfig> = {
  gold: {
    name: '金色主题',
    colors: {
      primary: new THREE.Color(0xffa500),
      secondary: new THREE.Color(0xff6600),
      accent: new THREE.Color(0xffcc00),
      background: new THREE.Color(0x000000),
      particles: {
        sphere: [
          new THREE.Color(0xffa500),
          new THREE.Color(0xff6600),
          new THREE.Color(0xffcc00),
        ],
        ring: [
          new THREE.Color(0xffffff),
          new THREE.Color(0xccddff),
        ],
        background: [
          new THREE.Color(0xffffff),
          new THREE.Color(0xaabbcc),
        ],
      },
    },
    bloom: {
      intensity: 1.5,
      threshold: 0.8,
    },
  },
  blue: {
    name: '蓝色主题',
    colors: {
      primary: new THREE.Color(0x0066cc),
      secondary: new THREE.Color(0x0099ff),
      accent: new THREE.Color(0x00ccff),
      background: new THREE.Color(0x000011),
      particles: {
        sphere: [
          new THREE.Color(0x0066cc),
          new THREE.Color(0x0099ff),
          new THREE.Color(0x00ccff),
        ],
        ring: [
          new THREE.Color(0xffffff),
          new THREE.Color(0xaaddff),
        ],
        background: [
          new THREE.Color(0xffffff),
          new THREE.Color(0x6699cc),
        ],
      },
    },
    bloom: {
      intensity: 1.2,
      threshold: 0.7,
    },
  },
  purple: {
    name: '紫色主题',
    colors: {
      primary: new THREE.Color(0x9933cc),
      secondary: new THREE.Color(0xcc66ff),
      accent: new THREE.Color(0xff99ff),
      background: new THREE.Color(0x110011),
      particles: {
        sphere: [
          new THREE.Color(0x9933cc),
          new THREE.Color(0xcc66ff),
          new THREE.Color(0xff99ff),
        ],
        ring: [
          new THREE.Color(0xffffff),
          new THREE.Color(0xddccff),
        ],
        background: [
          new THREE.Color(0xffffff),
          new THREE.Color(0x9966cc),
        ],
      },
    },
    bloom: {
      intensity: 1.8,
      threshold: 0.6,
    },
  },
  rainbow: {
    name: '彩虹主题',
    colors: {
      primary: new THREE.Color(0xff0000),
      secondary: new THREE.Color(0x00ff00),
      accent: new THREE.Color(0x0000ff),
      background: new THREE.Color(0x000000),
      particles: {
        sphere: [
          new THREE.Color(0xff0000),
          new THREE.Color(0xff9900),
          new THREE.Color(0xffff00),
          new THREE.Color(0x00ff00),
          new THREE.Color(0x0099ff),
          new THREE.Color(0x9900ff),
        ],
        ring: [
          new THREE.Color(0xffffff),
        ],
        background: [
          new THREE.Color(0xffffff),
        ],
      },
    },
    bloom: {
      intensity: 2.0,
      threshold: 0.5,
    },
  },
};

class ThemeManager {
  private currentTheme: ThemeConfig;
  private stateManager: StateManager;

  constructor(stateManager: StateManager) {
    this.stateManager = stateManager;
    this.currentTheme = themes.gold;
  }

  setTheme(themeName: string): void {
    if (themes[themeName]) {
      this.currentTheme = themes[themeName];
      this.stateManager.setState({ currentTheme: themeName as any });
      this.applyTheme();
    }
  }

  getCurrentTheme(): ThemeConfig {
    return this.currentTheme;
  }

  private applyTheme(): void {
    // 应用主题到粒子系统
    this.particleSystem.setColors(this.currentTheme.colors.particles);
    
    // 应用后处理效果
    this.bloomEffect.setIntensity(this.currentTheme.bloom.intensity);
    this.bloomEffect.setThreshold(this.currentTheme.bloom.threshold);
    
    // 更新背景
    this.scene.background = this.currentTheme.colors.background;
  }

  // 平滑过渡主题
  transitionTo(themeName: string, duration: number): void {
    const targetTheme = themes[themeName];
    if (!targetTheme) return;
    
    const startColors = { ...this.currentTheme.colors };
    const endColors = targetTheme.colors;
    
    // 使用 Tween.js 实现颜色过渡
    const tween = new TWEEN.Tween({ t: 0 })
      .to({ t: 1 }, duration)
      .easing(TWEEN.Easing.Cubic.InOut)
      .onUpdate((obj) => {
        const t = obj.t;
        
        // 插值颜色
        const primary = startColors.primary.clone().lerp(endColors.primary, t);
        const secondary = startColors.secondary.clone().lerp(endColors.secondary, t);
        // ... 其他颜色插值
        
        this.applyInterpolatedColors({
          primary,
          secondary,
          // ...
        });
      })
      .onComplete(() => {
        this.currentTheme = targetTheme;
      })
      .start();
  }
}
```

---

## 8. 音频响应

### 8.1 音频分析

```typescript
class AudioAnalyzer {
  private audioContext: AudioContext;
  private analyser: AnalyserNode;
  private dataArray: Uint8Array;
  private source: MediaElementAudioSourceNode | MediaStreamAudioSourceNode;

  constructor() {
    this.audioContext = new AudioContext();
    this.analyser = this.audioContext.createAnalyser();
    this.analyser.fftSize = 256;
    this.dataArray = new Uint8Array(this.analyser.frequencyBinCount);
  }

  async connectAudioElement(audio: HTMLAudioElement): Promise<void> {
    this.source = this.audioContext.createMediaElementSource(audio);
    this.source.connect(this.analyser);
    this.analyser.connect(this.audioContext.destination);
  }

  async connectMicrophone(): Promise<void> {
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
    this.source = this.audioContext.createMediaStreamSource(stream);
    this.source.connect(this.analyser);
  }

  getFrequencyData(): Uint8Array {
    this.analyser.getByteFrequencyData(this.dataArray);
    return this.dataArray;
  }

  // 获取低频 (贝斯)
  getBass(): number {
    const data = this.getFrequencyData();
    let sum = 0;
    for (let i = 0; i < 10; i++) {
      sum += data[i];
    }
    return sum / 10 / 255;
  }

  // 获取中频
  getMid(): number {
    const data = this.getFrequencyData();
    let sum = 0;
    for (let i = 10; i < 100; i++) {
      sum += data[i];
    }
    return sum / 90 / 255;
  }

  // 获取高频
  getHigh(): number {
    const data = this.getFrequencyData();
    let sum = 0;
    for (let i = 100; i < 128; i++) {
      sum += data[i];
    }
    return sum / 28 / 255;
  }

  // 获取整体音量
  getVolume(): number {
    const data = this.getFrequencyData();
    let sum = 0;
    for (let i = 0; i < data.length; i++) {
      sum += data[i];
    }
    return sum / data.length / 255;
  }
}

// 在粒子系统中使用音频数据
class AudioReactiveParticles {
  private audioAnalyzer: AudioAnalyzer;
  private particleSystem: ParticleSystem;

  constructor() {
    this.audioAnalyzer = new AudioAnalyzer();
    this.particleSystem = new ParticleSystem();
  }

  update(): void {
    const bass = this.audioAnalyzer.getBass();
    const mid = this.audioAnalyzer.getMid();
    const high = this.audioAnalyzer.getHigh();
    
    // 根据低频调整粒子大小
    this.particleSystem.setSizeMultiplier(1 + bass * 2);
    
    // 根据中频调整粒子速度
    this.particleSystem.setSpeedMultiplier(1 + mid * 3);
    
    // 根据高频调整粒子颜色
    this.particleSystem.setColorShift(high * 360);
    
    // 根据整体音量调整交互力度
    this.particleSystem.setInteractionForce(50 + this.audioAnalyzer.getVolume() * 100);
  }
}
```

---

## 9. 部署配置

### 9.1 Vite 配置

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import { resolve } from 'path';

export default defineConfig({
  base: './',
  build: {
    outDir: 'dist',
    assetsDir: 'assets',
    sourcemap: false,
    minify: 'terser',
    rollupOptions: {
      output: {
        manualChunks: {
          three: ['three'],
          tween: ['@tweenjs/tween.js'],
        },
      },
    },
  },
  server: {
    port: 3000,
    open: true,
  },
  resolve: {
    alias: {
      '@': resolve(__dirname, 'src'),
    },
  },
});
```

### 9.2 性能监控配置

```typescript
// 开发环境启用性能监控
if (import.meta.env.DEV) {
  import('stats.js').then((module) => {
    const Stats = module.default;
    const stats = new Stats();
    stats.showPanel(0); // 0: fps, 1: ms, 2: mb
    document.body.appendChild(stats.dom);
    
    // 在渲染循环中更新
    function animate() {
      stats.begin();
      // ... 渲染逻辑
      stats.end();
      requestAnimationFrame(animate);
    }
  });
}
```

---

## 10. 测试策略

### 10.1 单元测试

```typescript
// ParticleSystem.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { ParticleSystem } from './ParticleSystem';

describe('ParticleSystem', () => {
  let system: ParticleSystem;

  beforeEach(() => {
    system = new ParticleSystem({
      count: 1000,
      emitterType: 'sphere',
      gravity: -9.8,
      friction: 0.99,
      returnForce: 10,
      returnSpeed: 0.1,
      interactionRadius: 20,
      interactionForce: 50,
    });
  });

  it('should initialize with correct particle count', () => {
    expect(system.getParticleCount()).toBe(1000);
  });

  it('should update particle positions', () => {
    const initialPositions = system.getPositions().slice();
    system.update(0.016, { position: new Vector3(0, 0, 0), force: 50 });
    const newPositions = system.getPositions();
    
    // 至少有一些粒子移动了
    let moved = false;
    for (let i = 0; i < initialPositions.length; i++) {
      if (initialPositions[i] !== newPositions[i]) {
        moved = true;
        break;
      }
    }
    expect(moved).toBe(true);
  });

  it('should handle interaction within radius', () => {
    const particlePos = system.getPositionAt(0);
    const interactionPos = particlePos.clone().add(new Vector3(5, 0, 0));
    
    system.update(0.016, { position: interactionPos, force: 100 });
    
    const newPos = system.getPositionAt(0);
    // 粒子应该被推开
    expect(newPos.distanceTo(interactionPos)).toBeGreaterThan(
      particlePos.distanceTo(interactionPos)
    );
  });

  it('should return particles to target position', () => {
    const targetPos = system.getTargetPositionAt(0);
    
    // 先施加一个大的力
    system.update(0.016, { position: targetPos, force: 1000 });
    
    // 然后让粒子返回
    for (let i = 0; i < 100; i++) {
      system.update(0.016, { position: new Vector3(1000, 1000, 1000), force: 0 });
    }
    
    const finalPos = system.getPositionAt(0);
    expect(finalPos.distanceTo(targetPos)).toBeLessThan(1);
  });
});
```

### 10.2 性能测试

```typescript
// performance.test.ts
import { describe, it, expect } from 'vitest';
import { ParticleSystem } from './ParticleSystem';

describe('Performance', () => {
  it('should handle 50k particles at 60fps', () => {
    const system = new ParticleSystem({
      count: 50000,
      emitterType: 'sphere',
      gravity: 0,
      friction: 1,
      returnForce: 0,
      returnSpeed: 0,
      interactionRadius: 0,
      interactionForce: 0,
    });

    const frameTime = 1000 / 60; // 16.67ms
    const iterations = 100;
    let totalTime = 0;

    for (let i = 0; i < iterations; i++) {
      const start = performance.now();
      system.update(frameTime / 1000, { position: null, force: 0 });
      totalTime += performance.now() - start;
    }

    const avgFrameTime = totalTime / iterations;
    console.log(`Average frame time: ${avgFrameTime.toFixed(2)}ms`);
    
    // 应该在 16ms 内完成
    expect(avgFrameTime).toBeLessThan(16);
  });
});
```

---

## 11. 部署指南

### 11.1 构建生产版本

```bash
# 安装依赖
npm install

# 构建
npm run build

# 预览构建结果
npm run preview
```

### 11.2 部署到静态托管

```bash
# 部署到 GitHub Pages
npm run build
cd dist
git init
git add .
git commit -m "Deploy"
git push -f origin main:gh-pages

# 或部署到 Vercel
vercel --prod

# 或部署到 Netlify
netlify deploy --prod
```

### 11.3 Docker 部署

```dockerfile
# Dockerfile
FROM node:18-alpine as builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

---

## 12. 扩展功能

### 12.1 未来功能规划

1. **VR/AR 支持**: 使用 WebXR API 支持 VR 头显
2. **多人协作**: 使用 WebSocket 实现多人实时互动
3. **AI 交互**: 使用 TensorFlow.js 实现手势识别
4. **导出功能**: 支持导出为视频或 GIF
5. **自定义粒子**: 允许用户上传自定义粒子纹理
6. **物理引擎**: 集成 Matter.js 或 Cannon.js 实现更真实的物理效果

### 12.2 插件系统

```typescript
// 插件接口
interface ParticlePlugin {
  name: string;
  version: string;
  
  init?(system: ParticleSystem): void;
  update?(system: ParticleSystem, deltaTime: number): void;
  destroy?(): void;
}

// 插件管理器
class PluginManager {
  private plugins: Map<string, ParticlePlugin>;

  constructor() {
    this.plugins = new Map();
  }

  register(plugin: ParticlePlugin): void {
    this.plugins.set(plugin.name, plugin);
    plugin.init?.(this.particleSystem);
  }

  unregister(name: string): void {
    const plugin = this.plugins.get(name);
    if (plugin) {
      plugin.destroy?.();
      this.plugins.delete(name);
    }
  }

  update(deltaTime: number): void {
    for (const plugin of this.plugins.values()) {
      plugin.update?.(this.particleSystem, deltaTime);
    }
  }
}
```

---

## 13. 常见问题

### Q: 为什么粒子数量多了会卡顿？
A: 粒子数量增加会导致 CPU 和 GPU 负载增加。建议：
- 使用对象池减少内存分配
- 启用 Web Worker 进行并行计算
- 降低粒子大小或使用 LOD (Level of Detail)
- 启用硬件加速

### Q: 如何在移动设备上获得更好的性能？
A: 移动设备性能有限，建议：
- 将粒子数量限制在 10,000 以下
- 禁用复杂的后处理效果
- 使用更简单的着色器
- 降低渲染分辨率

### Q: 如何添加新的粒子效果？
A: 可以通过以下方式：
1. 继承 `Emitter` 基类创建新的发射器
2. 实现自定义着色器
3. 使用插件系统扩展功能

---

## 14. 参考资源

- Three.js 官方文档: https://threejs.org/docs/
- WebGL 教程: https://webglfundamentals.org/
- GPU Gems 粒子系统: https://developer.nvidia.com/gpugems/gpugems/particles-and-particles
- 着色器教程: https://www.shadertoy.com/
- 性能优化指南: https://developer.chrome.com/docs/devtools/performance/

---

## 15. 更新日志

### v1.0 (2026-05-28)
- 初始版本发布
- 实现基础粒子球体系统
- 实现触摸/鼠标交互
- 实现多种颜色主题
- 实现后处理效果 (Bloom, DOF)
- 完成 UI 控制面板
- 编写完整技术文档
