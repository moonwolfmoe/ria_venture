# Ria Venture

本项目是 **moonwolf_moe 于 2026 年完成的毕业设计**，基于 Unreal Engine（虚幻引擎）制作的第三人称冒险游戏项目，包含角色控制、敌人 AI、技能、道具、任务及交互界面等内容。

## 项目结构

主要游戏内容位于 `Content/` 目录，结构简述如下：

```text
ria_venture/
├── README.md                 # 项目说明
└── Content/                  # 游戏蓝图与资源
    ├── ThirdPerson/          # 第三人称蓝图、输入配置与地图
    ├── Player/               # 玩家相关资源
    ├── Characters/           # 角色模型与骨骼等资源
    ├── Animation/            # 动画与动画蓝图
    ├── Enemy/                # 敌人相关蓝图与资源
    ├── NPC/                  # NPC 与怪物刷新相关蓝图
    ├── AI_trees/             # AI 控制器、行为树与黑板
    ├── skill/                # 技能相关资源
    ├── Item/                 # 道具相关资源
    ├── Quest/                # 任务相关资源与数据
    ├── Trap/                 # 陷阱蓝图与资源
    ├── UI/                   # 菜单、背包、强化等界面
    ├── Base_Data/            # 数据表、接口、曲线、通知与组件
    ├── Mesh/                 # 场景模型
    ├── Materials/            # 材质
    ├── Textures/             # 纹理与图标
    ├── Particle/             # 粒子特效
    ├── Sound/                # 音效
    ├── Free_Magic/           # 魔法特效资源
    ├── Stylized_Rocks_Free/  # 风格化岩石资源
    ├── LevelPrototyping/     # 关卡原型资源
    └── test/                 # 测试资源
```

此外，`__ExternalActors__/` 与 `__ExternalObjects__/` 用于存放引擎管理的关卡外部对象数据，`Developers/` 与 `Collections/` 用于开发资源及资源集合管理。
