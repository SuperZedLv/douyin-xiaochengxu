# 技术架构

## 1. 总体结构

采用 Monorepo 管理公共模块和三款独立游戏。公共模块只提供通用能力，具体游戏保持独立入口、独立 AppID、配置、资源和构建产物。AppID 映射以 [APP_IDS.md](APP_IDS.md) 为唯一登记来源。

建议目录：

```text
douyin-xiaochengxu/
├── docs/
├── packages/
│   ├── core/
│   ├── renderer/
│   ├── input/
│   ├── animation/
│   ├── particles/
│   ├── audio/
│   ├── assets/
│   ├── storage/
│   └── platform/
├── games/
│   ├── crispy-squeeze/
│   ├── new-year-merge/
│   └── spring-cleaning/
├── tools/
├── tests/
├── scripts/
├── CLAUDE.md
└── README.md
```

该目录是目标结构，不代表官方小游戏工程允许任意目录直接作为上传根目录。每款游戏必须通过独立构建配置输出符合抖音官方规范的工程目录。

## 2. 技术原则

- TypeScript strict。
- Canvas 2D 渲染。
- 原生小游戏 API 通过 PlatformAdapter。
- 不依赖 DOM、window、document 等浏览器专属对象。
- 运行时能力以实际小游戏环境和官方 API 类型定义为准。
- 所有外部依赖先做兼容性、包体积和许可证评估。
- 物理模拟仅用于合成游戏，其他游戏不引入不必要物理依赖。

## 3. 核心接口草案

以下为内部抽象示意，必须根据官方 API 实现，不是抖音官方 API 声明。

```ts
interface GamePlatform {
  getSystemInfo(): Promise<SystemInfo>;
  getStorage(key: string): Promise<unknown>;
  setStorage(key: string, value: unknown): Promise<void>;
  vibrateShort(): void;
  canShare(): boolean;
  shareAppMessage(data: ShareData): void;
}
```

平台能力必须有 capability detection 和降级路径。接口不支持、权限未开放或调用失败时，核心玩法仍然可用。

## 4. 游戏生命周期

建议状态：
- BOOT
- LOADING
- READY
- PLAYING
- PAUSED
- RESULT
- DISPOSED

切换场景时释放不再使用的资源、触摸监听和音频实例。应用进入后台时暂停或降频；恢复前台时重新校验时间差和资源状态。

## 5. 资源管理

资源清单包含：
- id
- path
- type
- width / height（图片）
- duration（音频，可选）
- license
- source
- preloadGroup

图片和音频按首屏、当前关卡、后续内容分组加载。首屏仅加载必要资源。失败资源使用本地 fallback，不允许阻断启动。

## 6. 存档

每款游戏使用独立命名空间和 schemaVersion。写入采用安全序列化；读取时校验结构；迁移失败时保留原始数据备份并回退默认进度。

## 7. 性能

- 控制 Canvas 重绘区域和粒子数量。
- 对静态背景使用缓存图层。
- 避免每帧创建大量对象。
- 对粒子、碰撞体和短生命周期对象使用对象池。
- 监测帧时间、资源加载时间和内存趋势。
- 低端设备采用降级粒子数量和动画复杂度。

## 8. 构建

每款游戏单独构建为平台认可的小游戏工程。构建脚本必须校验入口、配置文件、资源路径和包体限制。具体文件名、分包策略、包体上限和上传规范以当期官方文档为准。
