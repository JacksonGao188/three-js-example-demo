# Three.js Example Demo

中文 | [English](./README.en.md)

基于 **React 18 + TypeScript + Three.js** 的 3D 可视化示例集合，使用 **pnpm** 作为包管理器。项目内置多个 Three.js 实战场景，统一封装在同一个页面中，支持在线切换示例、深色/浅色主题切换。

## 在线示例

- 仓库地址：<https://github.com/JacksonGao188/three-js-example-demo.git>

## 示例内容

| 示例 | 说明 | 主要技术点 |
| --- | --- | --- |
| 可视化排序算法 | 以 3D 柱状图动态展示冒泡排序、快速排序、选择排序、插入排序、希尔排序的过程 | `WebGLRenderer`、`OrbitControls`、`GridHelper`、`AxesHelper`、动画循环 |
| 萌三兄弟 | 加载 GLB 模型并展示三只可爱角色的旋转与光影效果 | `GLTFLoader`、`DRACOLoader`（Draco 压缩模型）、`OrthographicCamera`、阴影、`lil-gui` 实时调参 |
| 元素周期表 | 将化学元素以周期表、球体、螺旋、网格四种布局进行 3D 展示与平滑切换 | `CSS3DRenderer`、`CSS3DObject`、`OrbitControls`、`@tweenjs/tween.js` |
| 发光小球 | 带泛光（Bloom）后处理效果的发光小球场景，支持鼠标交互 | `EffectComposer`、`UnrealBloomPass`、`ShaderPass`、自定义 Shader、`lil-gui` 调参 |

## 功能特性

- **多示例切换**：顶部单选按钮切换不同 3D 示例，选中状态自动保存到 `localStorage`
- **主题切换**：右上角开关支持深色/浅色主题，主题偏好持久化到 `localStorage`
- **自定义 Hook**：封装 `useTheme`（主题）与 `useLilGui`（lil-gui 生命周期管理）
- **路径别名**：支持 `@/*`、`@styles/*`、`@hooks`、`@components` 等别名
- **pnpm 启动**：已移除 `yarn.lock`，使用 `pnpm-lock.yaml` 锁定依赖版本

## 技术栈

- React 18 + TypeScript 4
- Three.js 0.151
- Ant Design 5、@ant-design/icons
- @tweenjs/tween.js、lil-gui
- Webpack 5 + webpack-dev-server（基于 Create React App 配置自定义）
- pnpm 10

## 环境要求

- Node.js（建议 18+）
- pnpm 10+（`package.json` 已通过 `packageManager` 字段锁定为 `pnpm@10.25.0`）
- 如未安装 pnpm，可通过以下命令安装：

```bash
npm install -g pnpm
# 或使用 corepack
corepack enable
```

## 快速开始

```bash
# 安装依赖
pnpm install

# 启动开发服务器（默认 http://localhost:3000）
pnpm start

# 构建生产版本，产物输出到 build 目录
pnpm build

# 运行测试
pnpm test
```

> 说明：项目使用自定义 Webpack 配置，依赖需要扁平提升（hoisting），因此根目录 `.npmrc` 中配置了 `shamefully-hoist=true`，请勿删除。

## 可用脚本

| 命令 | 说明 |
| --- | --- |
| `pnpm start` | 启动开发环境，监听 `3000` 端口（可通过 `PORT` 环境变量修改） |
| `pnpm build` | 构建生产版本到 `build/` 目录 |
| `pnpm test` | 以监听模式运行 Jest 测试；CI 环境或传入 `--watchAll=false` 时只运行一次 |

## 目录结构

```text
.
├── config/                 # Webpack、Jest、环境变量等构建配置
├── public/                 # 静态资源（模型、贴图、字体、Draco 解码器等）
│   ├── draco/              # Draco 压缩模型解码器
│   ├── glb/                # GLB 模型资源
│   └── textures/           # 贴图/视频等纹理资源
├── scripts/                # start / build / test 启动脚本
├── src/
│   ├── components/         # 公共组件（Periodic 等）
│   ├── hooks/              # 自定义 Hooks（useTheme、useLilGui）
│   ├── pages/              # 示例页面
│   │   ├── layout/             # 整体布局与示例切换
│   │   ├── visualSortingAlgorithm/ # 可视化排序算法
│   │   ├── threeCuteBrothers/      # 萌三兄弟
│   │   ├── periodicTable/          # 元素周期表
│   │   └── glowingBall/            # 发光小球
│   ├── styles/             # 全局样式
│   ├── types/              # 类型声明
│   └── index.tsx           # 应用入口
├── .npmrc                  # pnpm 配置（shamefully-hoist=true）
├── pnpm-lock.yaml          # pnpm 锁文件
└── tsconfig.json           # TypeScript 配置
```

## 注意事项

- `public/` 下的模型、纹理等静态资源通过绝对路径（如 `/glb/threeCuteBrothers.glb`、`/draco/`）加载，部署时需保证站点部署在根路径下，或同步调整资源路径。
- 项目入口样式使用 `antd` 的全局样式（`antd/dist/antd`）。
- 首次安装依赖时 pnpm 可能会提示忽略构建脚本（`core-js`、`core-js-pure`），不影响本项目开发与构建。

## 浏览器支持

- 开发环境：最近 1 个版本的 Chrome / Firefox / Safari
- 生产环境：`>0.2%`、非 dead、排除 `op_mini all`（详见 `package.json` 的 `browserslist`）
