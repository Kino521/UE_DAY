# Unreal Engine 5 完整 50 天体系化课表（SYLLABUS）

> 覆盖 UE5 完整技术冰山（4 大层级 · 12 阶段 · 50 天）：先用 Day 001 建全局地图，再用 Day 002–004 逐个单独讲透玩法框架核心类，随后一路推进到动画、AI、渲染大世界、C++、GAS、多人联机与底层性能调优。

---

## 第一层：玩法框架、物理、蓝图与 UI（Day 001 – Day 016）

### 阶段 1：玩法框架与世界关卡核心逐个精讲（Day 001 – Day 005）
- **Day 001** (`day001_gameplay_framework_core`): 全景总览：用玩过的游戏看懂 UE5 玩法框架的 4 个核心角色
- **Day 002** (`day002_playercontroller_and_aicontroller`): 单独精讲 `PlayerController` 与 `AIController`：按键流向、鼠标与输入模式、镜头管理、`Possess` 切载具与 AI 接管
- **Day 003** (`day003_actor_pawn_character_component`): 单独精讲 `Actor`、`Pawn`、`Character` 与 `Component`：三代递进多出了什么能力？不同游戏物体该选哪一个？含根组件、世界/相对坐标与父子挂接（武器挂手里、炮塔挂坦克）
- **Day 004** (`day004_gamemode_gamestate_playerstate_gi`): 单独精讲 `GameMode`、`GameState`、`PlayerState` 与 `GameInstance`：回合规则、公开记分板、个人战绩与跨关数据边界
- **Day 005** (`day005_world_level_blueprint_volumes`): 单独精讲 `World` 与 `Level`（关卡）：`.umap` 地图、`World Settings`、关卡蓝图 `Level Blueprint`（何时能用/何时禁用）、子关卡 `Sublevel / Level Instance` 与 `Volume` 体积（出生点、触发区、空气墙、边界 `KillZ`）

### 阶段 2：资产数据与 Chaos 物理碰撞（Day 006 – Day 009）
- **Day 006** (`day006_asset_references_and_memory`): 资产与内存真相：硬引用 vs 软引用、引用链雪崩、`Size Map` 排查与 `Redirector`
- **Day 007** (`day007_data_driven_datatable_dataasset`): 数据驱动开发：`DataTable`、`DataAsset`、`CurveTable` 怎么让改数值不改逻辑
- **Day 008** (`day008_chaos_collision_and_traces`): Chaos 碰撞与空间检测：`Ignore / Overlap / Block` 响应矩阵、`LineTrace` 射线（枪械/交互瞄准）与范围扫描
- **Day 009** (`day009_physics_materials_ragdoll_destruction`): 物理模拟进阶：刚体物理、物理材质（脚步声/弹道反馈）、物理约束、布娃娃 `Ragdoll` 与 Chaos 破碎

### 阶段 3：蓝图深度架构、通信解耦与 Subsystem（Day 010 – Day 013）
- **Day 010** (`day010_blueprint_flow_tick_timers`): 蓝图执行节奏：白线执行流 vs 彩线数据流、三大生命周期，以及为什么用 `Timer` / `Timeline` 替代 `Event Tick`
- **Day 011** (`day011_containers_func_macro_event`): 蓝图数据建模与封装：`Struct` / `Enum` / `Array` / `Map` 与函数 / 宏 / 自定义事件的选择边界
- **Day 012** (`day012_blueprint_comm_four_ways`): 蓝图通信四大武器：直接引用、`Cast To`、蓝图接口（`Interface`）与事件分发器（`Event Dispatcher`）选型实战
- **Day 013** (`day013_ue5_subsystems_architecture`): UE5 `Subsystem` 子系统：告别臃肿的 `GameInstance` 和 `GameMode`，把全局系统拆干净

### 阶段 4：角色控制、Enhanced Input、相机与 UMG / CommonUI（Day 014 – Day 016）
- **Day 014** (`day014_enhanced_input_and_movement`): UE5 `Enhanced Input`（`IA` / `IMC` / 触发器 / 修饰器）+ `CharacterMovement` 核心手感调校
- **Day 015** (`day015_camera_system_and_game_feel`): 相机工程与打击感：`SpringArm` 防穿墙、`PlayerCameraManager`、视角平滑切换、FOV 与镜头震动
- **Day 016** (`day016_umg_mvvm_and_commonui`): UMG 与 `CommonUI`：布局锚点、虚拟化列表 `ListView`、告别每帧绑定转向事件驱动与 MVVM

---

## 第二层：动画、AI、渲染大世界与游戏流（Day 017 – Day 032）

### 阶段 5：角色动画全链路与 Motion Matching（Day 017 – Day 020）
- **Day 017** (`day017_skeleton_blendspace_animbp`): 骨骼动画与 `AnimBP`：`Skeleton`、`Blend Space` 混合空间、状态机与 UE5 线程安全动画更新
- **Day 018** (`day018_montage_notifies_layering`): 动作战斗手感核心：`Anim Montage`、插槽、连招分段、`Anim Notify` 攻击判定窗口与上下半身分层混合
- **Day 019** (`day019_root_motion_control_rig_ik`): 告别滑步与穿模：`Root Motion`、`Motion Warping`、`Control Rig` 脚部地形 IK 与 `Aim Offset`
- **Day 020** (`day020_ik_retargeting_and_motion_matching`): 跨骨骼重定向与次世代标杆：`IK Rig / Retargeter` 与 UE5 `Motion Matching`（动作匹配）如何终结庞大状态机

### 阶段 6：AI 决策、寻路感知与群体智能（Day 021 – Day 023）
- **Day 021** (`day021_navmesh_and_ai_perception`): AI 寻路与感知：`NavMesh` 导航网格、`NavLink` 跨障、`NavModifier` 地形代价与 `AI Perception` 视觉/听觉/受击感知
- **Day 022** (`day022_behavior_tree_vs_statetree`): AI 决策双引擎：行为树（`Behavior Tree` + `Blackboard`）对比 UE5 新一代 `StateTree`
- **Day 023** (`day023_eqs_and_mass_entity`): 战术走位与万级人群：`EQS` 环境查询找掩体/拉距离，以及 UE5 `Mass Entity` 大规模人群框架

### 阶段 7：材质渲染、次世代大世界、特效与音频（Day 024 – Day 029）
- **Day 024** (`day024_pbr_materials_instances_mpc`): PBR 物理材质与工程化：母材质 → 材质实例、运行时动态材质（受击/溶解）与全局参数 `MPC`
- **Day 025** (`day025_post_process_and_nanite`): 屏幕后处理与 `Nanite` 虚拟微多边形：后处理调色/描边、`Nanite` 原理与适用边界
- **Day 026** (`day026_lighting_lumen_and_vsm`): 灯光基础（太阳光/点光源/聚光灯/天空光/大气雾）、`Lumen` 实时全局光照与 `VSM` 虚拟阴影：原理、漏光排查与性能权衡
- **Day 027** (`day027_world_partition_pcg_landscape`): 大世界构建基座：`World Partition` 空间流送、`HLOD`、`Data Layers`、地形与 `PCG` 程序化生成
- **Day 028** (`day028_niagara_particle_system`): `Niagara` 粒子特效全解：CPU vs GPU 粒子、刀光拖尾 `Ribbon`、碰撞事件回传与蓝图联动
- **Day 029** (`day029_metasounds_and_sequencer`): 听觉与电影过场：`MetaSounds` 程序化音频（动态混音/脚步声）与 `Sequencer` 实时过场无缝衔接

### 阶段 8：数据持久化、异步流送与本地化（Day 030 – Day 032）
- **Day 030** (`day030_savegame_serialization_versioning`): `SaveGame` 存档系统：为什么不能存场景物体引用、纯数据序列化、异步读写与跨版本兼容
- **Day 031** (`day031_async_loading_asset_manager_streaming`): 消灭加载卡顿：软引用异步加载、`Asset Manager` 与 `Level Streaming` 无缝切换
- **Day 032** (`day032_string_types_localization_settings`): `FName / FString / FText` 区别、全球多语言本地化与 `GameUserSettings` 画质/超分设置

---

## 第三层：UE C++、商业级 GAS 与多人联机（Day 033 – Day 043）

### 阶段 9：UE C++、反射系统（UHT）与垃圾回收（GC）（Day 033 – Day 036）
- **Day 033** (`day033_cpp_blueprint_hybrid_uht`): 蓝图与 C++ 混编边界 + UE 反射系统（`UHT`：`UCLASS / UPROPERTY / UFUNCTION` 揭秘）
- **Day 034** (`day034_uobject_gc_and_smart_pointers`): UE 垃圾回收（`GC`）与内存安全：`UObject`、`TObjectPtr`、忘加 `UPROPERTY` 崩溃根因与智能指针
- **Day 035** (`day035_cpp_delegates_and_containers`): C++ 委托全家族（单播/多播/动态多播）与 `TArray / TMap / TSet` 性能陷阱
- **Day 036** (`day036_modules_plugins_game_features`): 模块化与插件工程：`.uproject`、`Build.cs`、Module 加载阶段与 `Game Feature Plugins`

### 阶段 10：商业级技能与数值框架 —— GAS（Day 037 – Day 039）
- **Day 037** (`day037_gas_philosophy_tags_asc`): 为什么大型 RPG/动作游戏都用 GAS？`GameplayTag` 层级状态标签与 `ASC` 放置策略
- **Day 038** (`day038_attribute_set_and_gameplay_effect`): `AttributeSet` 属性数值计算与 `GameplayEffect` 数据驱动 Buff/扣血/堆叠结算
- **Day 039** (`day039_gameplay_ability_tasks_cues`): `GameplayAbility` 技能冷却/消耗/打断、`AbilityTask` 异步蒙太奇与 `GameplayCue` 表现解耦

### 阶段 11：多人联机网络架构（Networking & Replication）（Day 040 – Day 043）
- **Day 040** (`day040_cs_authority_and_net_roles`): C/S 权威模型：主机房 vs 专用服务器、网络角色三态与核心类在服务器/客户端的存在矩阵
- **Day 041** (`day041_replication_repnotify_and_rpc`): 属性复制（`RepNotify` + 条件裁剪）vs `RPC`（Server / Client / Multicast）与所有权选型
- **Day 042** (`day042_net_relevancy_iris_and_prediction`): 网络相关性裁剪、`Iris` 同步演进，以及移动组件的客户端预测与延迟纠偏
- **Day 043** (`day043_gas_multiplayer_prediction_lab`): GAS 联机技能预测（`Prediction Key`）与 4 人联机战斗完整同步架构复盘

---

## 第四层：底层三线程、性能剖析与工程化发布（Day 044 – Day 050）

### 阶段 12：渲染管线、性能调优、自动化工具与打包发布（Day 044 – Day 050）
- **Day 044** (`day044_three_threads_and_stat_triage`): UE 三线程心脏（`Game → Render → RHI → GPU`）与 `stat unit` 定位 CPU vs GPU 瓶颈
- **Day 045** (`day045_unreal_insights_deep_profiling`): 官方剖析神器 `Unreal Insights`：追踪 CPU 耗时、GC 尖刺、内存分布与加载卡顿
- **Day 046** (`day046_rendering_pipeline_and_gpu_opt`): 延迟渲染 vs 前向渲染完整一帧顺序 + GPU 优化（过绘、Shader Complexity、Nanite/Lumen）
- **Day 047** (`day047_cpu_memory_opt_and_pooling`): CPU 与内存优化专项：Tick 治理、对象池、ISM/HISM 合批与纹理流送池
- **Day 048** (`day048_hlsl_custom_shaders_intro`): 着色器入门：HLSL、Custom Material Node 与 Global Shader 认知
- **Day 049** (`day049_editor_automation_euw_python_ci`): 编辑器提效与工程门禁：`Editor Utility Widget`、UE Python 批处理与自动化测试
- **Day 050** (`day050_cooking_packaging_patching_graduation`): 打包发布全链路：`Cooking`、`.pak / .utoc`、分包热更思路与 50 天全栈毕业图谱
