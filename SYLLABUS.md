# Unreal Engine 5 完整 90 天冰山体系总课表（SYLLABUS）

> 本课表将 Unreal Engine 5 完整技术冰山划分为 **4 大层级 · 12 大阶段 · 90 节每日深度课**。
> 每节课固定包含：**高清 SVG + Mermaid 原理图**、**为什么这样设计（Design Rationale）**、**蓝图/C++ 实战推演**、**高频踩坑指南**、**真实官方视频与文档精读**以及**分层练习题与参考解析**。

---

## 第一层：玩法框架与蓝图筑基（Day 001 – Day 025）

### 阶段 1：引擎世界观、玩法框架与资产引用体系（Day 001 – Day 006）
- **Day 001** (`day001_gameplay_framework_overview`): UE5 玩法框架全景：GameInstance / World / GameMode / PlayerController / Pawn 为什么这样分层
- **Day 002** (`day002_soul_and_body_possess`): 灵魂与肉身分离的奥秘：PlayerController、AIController 与 Possess 附身机制深挖
- **Day 003** (`day003_gamestate_playerstate_lifecycle`): 关卡与数据边界：GameState、PlayerState、World Settings 与切关生命周期
- **Day 004** (`day004_asset_references_memory`): 资产系统与内存危机：Hard Reference vs Soft Reference、引用链雪崩与 Redirector
- **Day 005** (`day005_data_driven_design`): 数据驱动开发入门：DataTable、DataAsset、CurveTable 与策划解耦之道
- **Day 006** (`day006_stage1_architecture_review`): 阶段 1 架构复盘：从零设计多关卡闯关游戏的数据归属与核心类拓扑图

### 阶段 2：Actor、Component 与 Chaos 物理碰撞（Day 007 – Day 012）
- **Day 007** (`day007_actor_component_composition`): 万物皆 Actor：UObject → Actor → Pawn → Character 继承链与组合优于继承的设计哲学
- **Day 008** (`day008_transform_scene_vs_actor_component`): 空间变换与层级树：Root Component、SceneComponent vs ActorComponent 与世界/相对坐标
- **Day 009** (`day009_chaos_collision_matrix`): Chaos 碰撞体系详解：Object Type、Collision Channel 与双向响应矩阵（Ignore/Overlap/Block）
- **Day 010** (`day010_trace_and_sweep_queries`): 空间查询大师：LineTrace / SphereTrace / BoxTrace / Sweep 与枪械、近战、交互判定
- **Day 011** (`day011_physics_materials_constraints_ragdoll`): 物理模拟进阶：Simulate Physics、物理材质（Physical Material）、物理约束与布娃娃 Ragdoll
- **Day 012** (`day012_chaos_destruction_stage2_lab`): Chaos Destruction 破坏系统与阶段 2 实战推演（感应门、陷阱与可复用血量组件）

### 阶段 3：蓝图深度编程、通信解耦与 Subsystem 架构（Day 013 – Day 019）
- **Day 013** (`day013_blueprint_vm_and_lifecycle`): 蓝图底层原理：Blueprint VM 虚拟机、执行流（白线）vs 数据流（彩线）与三大生命周期
- **Day 014** (`day014_tick_timer_timeline_philosophy`): 为什么不能滥用 Event Tick？深入 Timer、Timeline 与事件驱动的帧率哲学
- **Day 015** (`day015_containers_func_macro_event`): 数据建模与封装边界：Struct/Enum/Array/Set/Map 与 Function vs Macro vs Custom Event
- **Day 016** (`day016_comm_direct_ref_and_cast`): 蓝图通信四大武器（上）：Direct Reference 与 Cast To 的隐性硬引用耦合陷阱
- **Day 017** (`day017_comm_interface_and_dispatcher`): 蓝图通信四大武器（下）：Blueprint Interface（接口）与 Event Dispatcher（广播）解耦实战
- **Day 018** (`day018_ue5_subsystems_architecture`): UE5 现代架构神器：Subsystem（GameInstance / World / LocalPlayer）告别上帝类
- **Day 019** (`day019_stage3_decoupled_interaction_lab`): 阶段 3 综合实战：零耦合通用交互系统与全局事件总线设计

### 阶段 4：角色控制、Enhanced Input、相机与 UMG / CommonUI（Day 020 – Day 025）
- **Day 020** (`day020_enhanced_input_system`): UE5 Enhanced Input 深挖：为什么废弃旧输入系统？IA、IMC、Trigger 与 Modifier 原理
- **Day 021** (`day021_character_movement_deep_dive`): CharacterMovementComponent 深度拆解：移动模式、旋转控制与手感参数调校
- **Day 022** (`day022_camera_system_and_game_feel`): 相机工程：SpringArm 防穿墙、PlayerCameraManager、镜头混合与打击镜头震动
- **Day 023** (`day023_umg_slate_layout_listview`): UMG 布局与自适应：Slate 底层关系、Anchors 锚点、DPI 缩放曲线与虚拟化列表 ListView
- **Day 024** (`day024_ui_event_driven_mvvm_commonui`): UI 性能与架构革命：告别 Property Binding，拥抱事件驱动、UMG Viewmodel (MVVM) 与 CommonUI
- **Day 025** (`day025_tier1_capstone_prototype`): 第一层总复盘：完整推演《单机迷你动作原型》端到端玩法架构闭环

---

## 第二层：动画、AI、渲染大世界与游戏流（Day 026 – Day 058）

### 阶段 5：角色动画全链路与次世代 Motion Matching（Day 026 – Day 033）
- **Day 026** (`day026_skeleton_blendspace_additive`): 骨骼动画基石：Skeleton、SkeletalMesh、Additive Animation 与 1D/2D Blend Space
- **Day 027** (`day027_animbp_thread_safe_update`): Animation Blueprint 双图表机制与 UE5 Thread-Safe 线程安全动画更新
- **Day 028** (`day028_state_machine_inertialization_layering`): 状态机设计原则、惯性混合（Inertialization）与 Layered Blend Per Bone 上下半身分离
- **Day 029** (`day029_anim_montage_slot_notifies`): 战斗打击感核心：Anim Montage、Slot 插槽、Section 连招跳转与 Anim Notify / Notify State
- **Day 030** (`day030_root_motion_and_motion_warping`): 告别滑步：Root Motion（根运动）原理、边界与 Motion Warping 动作扭曲对齐
- **Day 031** (`day031_control_rig_ik_aim_offset`): Control Rig 程序化骨骼绑定：脚部地形 IK、手部持枪对齐与 Aim Offset
- **Day 032** (`day032_ik_rig_and_retargeting`): 跨骨骼动作复用革命：IK Rig 与 IK Retargeter 动画重定向底层原理
- **Day 033** (`day033_motion_matching_ue5`): UE5 次世代移动标杆：Motion Matching（动作匹配）如何终结庞大状态机？

### 阶段 6：AI 决策、寻路感知与群体智能（Day 034 – Day 040）
- **Day 034** (`day034_navmesh_navlink_navmodifier`): 寻路基石：Recast NavMesh 烘焙原理、NavLinkProxy 跨越障碍与 NavModifier 地形代价
- **Day 035** (`day035_ai_perception_system`): AI Perception 感知系统：视锥遮挡、听觉刺激、伤害感知与记忆遗忘机制
- **Day 036** (`day036_behavior_tree_blackboard`): 行为树（Behavior Tree）与黑板（Blackboard）：Selector/Sequence/Decorator 打断机制深挖
- **Day 037** (`day037_ue5_statetree_architecture`): UE5 新一代决策引擎：StateTree（状态树）为什么正在成为行为树的接班人？
- **Day 038** (`day038_eqs_tactical_positioning`): 战术空间智能：EQS（Environment Query System）生成器、评分项与掩体/风筝走位
- **Day 039** (`day039_mass_entity_ecs_crowds`): 万级群体架构：Mass Entity（UE5 ECS 面向数据框架）与视距分级（LOD）模拟原理
- **Day 040** (`day040_stage6_boss_squad_ai_lab`): 阶段 6 综合实战：设计带警戒状态、掩体射击与小队协同的 AI 完整架构

### 阶段 7：材质渲染、Lumen/Nanite、大世界与特效音频（Day 041 – Day 052）
- **Day 041** (`day041_pbr_rendering_fundamentals`): PBR 物理渲染核心：BaseColor/Metallic/Roughness/Normal/AO 与能量守恒原理
- **Day 042** (`day042_material_instances_and_mpc`): 材质工程化：Master Material → Material Instance → Dynamic Material 与 MPC 全局参数
- **Day 043** (`day043_post_process_and_screen_fx`): 后处理与风格化：Post Process Volume、Tonemapper 与自定义屏幕后处理材质
- **Day 044** (`day044_nanite_virtualized_geometry`): Nanite 虚拟化微多边形几何体：Cluster 剔除原理、为何告别传统 LOD 及其适用边界
- **Day 045** (`day045_lumen_global_illumination`): Lumen 实时全局光照与反射：SDF、软件光追 vs 硬件光追与漏光治理
- **Day 046** (`day046_virtual_shadow_maps`): Virtual Shadow Maps (VSM) 与 UE5 阴影体系的性能权衡
- **Day 047** (`day047_world_partition_hlod_datalayers`): 大世界基座：World Partition 空间流送、OFPA 协作、HLOD 与 Data Layers
- **Day 048** (`day048_landscape_foliage_pcg`): 地形、植被与程序化革命：Landscape、Foliage 与 UE5 PCG（程序化内容生成）原理
- **Day 049** (`day049_niagara_particle_architecture`): Niagara 粒子特效架构：System/Emitter/Module 管线、CPU vs GPU 粒子与蓝图联动
- **Day 050** (`day050_niagara_advanced_ribbons_events`): Niagara 进阶：网格体发射、粒子碰撞回传玩法与 Ribbon 刀光拖尾原理
- **Day 051** (`day051_metasounds_procedural_audio`): MetaSounds 程序化音频引擎：节点音频合成、物理材质脚步声与动态战斗混音
- **Day 052** (`day052_sequencer_cinematics_gameplay`): Sequencer 电影级过场系统：多机位轨道、Gameplay 无缝衔接与实时过场架构

### 阶段 8：数据持久化、异步流送加载与本地化工程（Day 053 – Day 058）
- **Day 053** (`day053_savegame_serialization_versioning`): SaveGame 存档系统深度设计：纯数据序列化、为何不能存 Actor 指针与版本迁移
- **Day 054** (`day054_async_loading_streamable_manager`): 消灭卡顿的艺术：软引用 + Async Load 异步加载与 StreamableManager 原理
- **Day 055** (`day055_asset_manager_primary_assets`): Asset Manager 与 Primary Asset：大型项目资产扫描、分包与预加载治理
- **Day 056** (`day056_level_streaming_seamless_travel`): 关卡流送（Level Streaming）、Streaming Sources 与无缝大地图过渡加载设计
- **Day 057** (`day057_fname_fstring_ftext_localization`): FName / FString / FText 底层内存差异与全球多语言本地化（Localization）管线
- **Day 058** (`day058_game_user_settings_tier2_review`): GameUserSettings 画质/超分（TSR/DLSS）配置与第二层全景复盘

---

## 第三层：C++ 底层、商业级 GAS 与多人联机（Day 059 – Day 080）

### 阶段 9：UE C++、反射系统（UHT）与垃圾回收（GC）（Day 059 – Day 065）
- **Day 059** (`day059_cpp_vs_blueprint_architecture`): 蓝图与 C++ 混编黄金法则：商业团队为何双剑合璧？性能与协作边界拆解
- **Day 060** (`day060_uobject_reflection_uht`): UE 反射魔法（Unreal Header Tool, UHT）：UCLASS / USTRUCT / UENUM 如何打通编译器与编辑器
- **Day 061** (`day061_uproperty_ufunction_specifiers`): UPROPERTY 与 UFUNCTION 精讲：BlueprintCallable、ImplementableEvent 与 NativeEvent 区别
- **Day 062** (`day062_ue_gc_memory_tobjectptr`): UE 内存管理与垃圾回收（GC）：可达性分析、Cluster、TObjectPtr 与野指针崩溃根因
- **Day 063** (`day063_smart_pointers_and_ue_containers`): 非 UObject 智能指针与容器：TSharedPtr / TUniquePtr / TWeakPtr 与 TArray / TMap 性能陷阱
- **Day 064** (`day064_cpp_delegates_all_types`): C++ 委托（Delegate）全家族：单播、多播、动态多播与跨模块解耦通信
- **Day 065** (`day065_modules_plugins_game_features`): 模块化与插件工程：.uproject、Build.cs、Module 加载阶段与 Game Feature Plugins

### 阶段 10：商业级技能与数值框架 —— GAS（Day 066 – Day 072）
- **Day 066** (`day066_why_gas_architecture`): 为什么商业动作/RPG 都用 GAS？彻底告别布尔状态地狱的设计哲学
- **Day 067** (`day067_gameplay_tags_system`): GameplayTag 全引擎威力：层级标签树、标签容器匹配与无耦合状态互斥
- **Day 068** (`day068_asc_placement_and_init`): AbilitySystemComponent (ASC) 放置策略（Character vs PlayerState）与初始化生命周期
- **Day 069** (`day069_attribute_set_and_calculations`): AttributeSet 属性集与数值计算：BaseValue vs CurrentValue、钳制与 ExecutionCalculation
- **Day 070** (`day070_gameplay_effect_data_driven`): GameplayEffect (GE) 数据驱动精髓：Instant / Duration / Infinite、堆叠与周期结算
- **Day 071** (`day071_gameplay_ability_and_tasks`): GameplayAbility (GA) 与 AbilityTask：激活策略、冷却/消耗、打断与异步蒙太奇协同
- **Day 072** (`day072_gameplay_cue_and_gas_capstone`): GameplayCue 表现解耦与 GAS 复杂技能《烈焰护盾/蓄力斩》全栈建模实战

### 阶段 11：多人联机网络架构（Networking & Replication）（Day 073 – Day 080）
- **Day 073** (`day073_client_server_authority`): C/S 权威模型：Listen Server vs Dedicated Server 与“永不信任客户端”安全铁律
- **Day 074** (`day074_net_roles_and_framework_matrix`): 网络角色三态与存在性矩阵：Authority / Autonomous / Simulated 与 GameMode/GameState 真相
- **Day 075** (`day075_property_replication_repnotify`): 属性复制（Property Replication）与 RepNotify：状态同步机制与条件裁剪（COND_）
- **Day 076** (`day076_rpc_and_ownership`): RPC（Server / Client / NetMulticast）与 Ownership 所有权：何时用 RPC vs RepNotify？
- **Day 077** (`day077_net_relevancy_priority_iris`): 网络相关性（Net Relevancy）、优先级与 Replication Graph / UE5 Iris 同步演进
- **Day 078** (`day078_client_side_prediction_movement`): 高延迟手感拯救者：CharacterMovement 客户端预测、时间戳校验与平滑纠偏
- **Day 079** (`day079_gas_multiplayer_prediction`): GAS 多人联机预测（Prediction Key）与技能同步避坑指南
- **Day 080** (`day080_stage11_multiplayer_architecture_lab`): 阶段 11 综合实战：将单机战斗原型升级为防作弊、低延迟的 4 人联机架构

---

## 第四层：引擎底层原理、性能剖析与工程化（Day 081 – Day 090）

### 阶段 12：三线程渲染管线、性能调优、工具链与打包发布（Day 081 – Day 090）
- **Day 081** (`day081_three_threads_architecture`): UE 三线程引擎心脏：Game Thread → Render Thread → RHI Thread → GPU 帧流水与木桶瓶颈
- **Day 082** (`day082_stat_commands_bottleneck_triage`): 性能排查第一课：stat unit / stat fps / stat scenerendering 精准定位 CPU vs GPU 瓶颈
- **Day 083** (`day083_unreal_insights_profiling`): 官方剖析神器 Unreal Insights：CPU Timing、GC 尖刺、Memory Insights 与加载卡顿追踪
- **Day 084** (`day084_rendering_pipeline_deferred_forward`): UE5 渲染管线全景：Deferred（G-Buffer）vs Forward 渲染与完整一帧绘制顺序
- **Day 085** (`day085_gpu_optimization_nanite_lumen_overdraw`): GPU 优化专项：Shader Complexity、半透明过绘（Overdraw）与 Nanite/Lumen 开销治理
- **Day 086** (`day086_cpu_memory_pooling_instancing`): CPU 与内存优化专项：Tick 治理、对象池、ISM/HISM 实例化合批与 Texture Streaming Pool
- **Day 087** (`day087_hlsl_custom_shaders_intro`): 着色器进阶入门：HLSL 与 Custom Material Node、Global Shader 与渲染扩展认知
- **Day 088** (`day088_editor_utility_widgets_python`): 编辑器生产力倍增：Editor Utility Widget (EUW) 与 UE Python 资产批处理自动化
- **Day 089** (`day089_automation_testing_gauntlet_ci`): 自动化测试与 CI 工程化：Functional Testing、Gauntlet 自动化压测与规范门禁
- **Day 090** (`day090_cooking_packaging_patching_graduation`): 打包发布全链路：Cooking、Zen Store / `.pak` / `.utoc`、Chunk 分包热更与 90 天毕业复盘
