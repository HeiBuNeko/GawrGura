# Gawr Gura

Gawr Gura（がうる・ぐら）三维模型资源仓库，包含源文件、交换格式与贴图，便于在 Blender、Unity 等工具中导入与继续制作。

![Gawr Gura](https://hololive.hololivepro.com/wp-content/uploads/2024/05/Gawr-Gura_pr-img_01.png)

## 模型概览

| 项目 | 说明 |
| --- | --- |
| 角色 | Gawr Gura / がうる・ぐら |
| 网格 | `GawrGura.001`（约 13.9 万顶点、22.8 万三角面） |
| 骨骼 | 374 根，根节点 `GawrGura_arm` |
| 材质 | 21 个（含描边材质 `OH_Outline_Material`） |
| 动画 | 当前文件未包含动画片段 |
| 贴图 | `body.png`、`hair.png`、`face.png` |

## 目录结构

```text
.
├── GawrGura.blend          # Blender 源文件
├── GawrGura.fbx            # FBX 交换格式
├── GawrGura.glb            # glTF 二进制（贴图已内嵌）
├── GawrGura.gltf           # glTF JSON（依赖 .bin 与 textures/）
├── GawrGura.bin            # glTF 几何缓冲
├── textures/
│   ├── body.png            # 4096 × 4096，服装与身体
│   ├── hair.png            # 4096 × 4096，头发
│   └── face.png            # 2048 × 2048，面部
├── .gitignore
└── README.md
```

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `GawrGura.blend` | 继续编辑网格、材质、骨骼时使用 |
| `GawrGura.fbx` | 导入 Unity、Maya 等 DCC / 引擎 |
| `GawrGura.glb` | 单文件分发，适合预览与网页查看 |
| `GawrGura.gltf` + `GawrGura.bin` + `textures/` | 分离式 glTF，方便单独替换贴图 |

使用 `GawrGura.gltf` 时请保持 `GawrGura.bin` 与 `textures/` 的相对路径不变。

## 贴图

| 贴图 | 分辨率 | 覆盖范围 |
| --- | --- | --- |
| [`textures/body.png`](textures/body.png) | 4096 × 4096 | 服装、帽子、身体 |
| [`textures/hair.png`](textures/hair.png) | 4096 × 4096 | 前发、后发、侧发、双马尾 |
| [`textures/face.png`](textures/face.png) | 2048 × 2048 | 面部、眼睛、嘴巴 |

材质名称沿用模型原始命名，例如 `服`、`帽子`、`前髪`、`顔`、`瞳`。多数材质为透明混合并开启双面。

## 使用建议

1. 在 Blender 中打开 `GawrGura.blend`，或导入 `GawrGura.fbx` / `GawrGura.glb`。
2. 导入 Unity 时优先使用 FBX；若使用 glTF，请将 `textures/` 一并放入工程。
3. 头发、帽子、面部相关材质依赖透明通道，导入后如出现排序或镂空异常，请检查透明模式与渲染队列。

## 角色简介

> 「ドーモ！！サメデス！！今日はもうサメのこと、考えた？」

「海底つまらんすぎてワロタ」って言いながら地上にやってきたアトランティスの末裔。  
她最喜欢的衣服（包括鲨鱼帽）都是在日本买的。据本人说，空闲时喜欢和海洋生物聊天。

### 资料

| 项目 | 内容 |
| --- | --- |
| 生日 | 6 月 20 日 |
| 初配信 | 2020 年 9 月 13 日 |
| 身高 | 141 cm |
| 所属 | hololive English -Myth- |
| 原画 | 甘城なつき |
| 粉丝名 | chumbuds |
| 配信标签 | `#gawrgura` |
| 同人标签 | `#gawrt` |

### 官方链接

- [YouTube](https://www.youtube.com/channel/UCoSrY_IQQVpmIRZ9Xf-y93g)
- [X / Twitter](https://x.com/gawrgura)
- [hololive 官方介绍页](https://hololive.hololivepro.com/talents/gawr-gura/)

## 宣传图

| | |
| --- | --- |
| ![宣传图 02](https://hololive.hololivepro.com/wp-content/uploads/2020/07/Gawr-Gura_pr-img_02.png) | ![宣传图 03](https://hololive.hololivepro.com/wp-content/uploads/2020/07/Gawr-Gura_pr-img_03.png) |
| ![宣传图 04](https://hololive.hololivepro.com/wp-content/uploads/2020/07/Gawr-Gura_pr-img_04.png) | ![宣传图 05](https://hololive.hololivepro.com/wp-content/uploads/2020/07/Gawr-Gura_pr-img_05.png) |
| ![宣传图 06](https://hololive.hololivepro.com/wp-content/uploads/2020/07/Gawr-Gura_pr-img_06.png) | ![宣传图 07](https://hololive.hololivepro.com/wp-content/uploads/2020/07/Gawr-Gura_pr-img_07.png) |

## 版权

Gawr Gura 角色、立绘、宣传图及相关知识产权归 **COVER Corp. / hololive** 所有。  
本仓库仅整理三维模型与贴图资源，使用时请遵守官方二次创作与素材使用规范。
