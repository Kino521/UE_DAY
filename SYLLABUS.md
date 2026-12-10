# Unreal Engine 5 完整 45 天高密度课表（SYLLABUS）

> 不删任何核心模块，将 UE5 完整技术冰山（4 大层级 · 12 阶段）压缩为 **45 天高密度每日课程**。
> 每课直奔重点：**先给全景结论与 SVG 图 → 痛点直击拆解核心机制与“为什么这样设计” → 蓝图/C++ 关键运行流 → 避坑清单 → Epic 官方视频与文档 → 精选实战题**。

---

## 第一层：玩法框架、物理、蓝图与 UI（Day 001 – Day 012）

### 阶段 1：玩法框架与资产数据体系（Day 001 – Day 003）
- **Day 001** (`day001_gameplay_framework_core`): 玩法框架一次吃透：三层生命周期、PlayerController/AIController 的 Possess 机制，以及 GameMode 与 GameState/PlayerState 为何分离
- **Day 002** (`day002_asset_references_and_memory`): 资产系统与内存杀手：Hard Reference vs Soft Reference、引用链雪崩、Size Map 排查与 Redirector
- **Day 003** (`day003_data_driven_datatable_dataasset`): 数据驱动开发：DataTable、DataAsset、CurveTable 选型与策划/程序彻底解耦

### 阶段 2：Actor、Component 与 Chaos 物理碰撞（Day 004 – Day 006）
- **Day 004** (`day004_actor_component_and_transforms`): 万物皆 Actor：UObject→Actor→Pawn→Character 继承链、SceneComponent vs ActorComponent 与世界/相对坐标
- **Day 005** (`day005_chaos_collision_and_traces`): Chaos 碰撞与空间查询：Object Type / 碰撞响应矩阵（Ignore/Overlap/Block）与 LineTrace / SphereTrace / Sweep 判定
- **Day 006** (`day006_physics_materials_ragdoll_destruction`): 物理模拟进阶：Simulate Physics、物理材质（脚步声/弹道）、物理约束、Ragdoll 与 Chaos Destruction 破碎

### 阶段 3：蓝图深度架构、通信解耦与 Subsystem（Day 007 – Day 009）
- **Day 007** (`day007_blueprint_vm_tick_timers`): 蓝图底层与帧率哲学：Blueprint VM、执行流/数据流、三大生命周期，以及为什么用 Timer/Timeline 替代 Event Tick
- **Day 008** (`day008_blueprint_comm_and_decoupling`): 蓝图通信四大武器与数据封装：Struct/Map、Function vs Macro vs Event，以及 Direct Ref / Cast / Interface / Event Dispatcher 精准选型
- **Day 009** (`day009_ue5_subsystems_architecture`): UE5 现代架构利器：GameInstance / World / LocalPlayer Subsystem 拆解上帝类 + 零耦合交互实战

### 阶段 4：角色控制、Enhanced Input、相机与 UMG / CommonUI（Day 010 – Day 012）
- **Day 010** (`day010_enhanced_input_and_movement`): UE5 Enhanced Input（IA / IMC / Trigger / Modifier）+ CharacterMovementComponent 核心手感参数与旋转模式
- **Day 011** (`day011_camera_system_and_game_feel`): 相机工程与打击感：SpringArm 防穿墙、PlayerCameraManager、视角混合（Blend）、FOV 与 Camera Shake
- **Day 012** (`day012_umg_mvvm_and_commonui`): UMG 与 CommonUI 工程化：Slate 底层、锚点/DPI、虚拟化列表 ListView、告别 Property Binding 转向事件驱动与 MVVM

---

## 第二层：动画、AI、渲染大世界与游戏流（Day 013 – Day 028）

### 阶段 5：角色动画全链路与 Motion Matching（Day 013 – Day 016）
- **Day 013** (`day013_skeleton_blendspace_animbp`): 骨骼动画与 AnimBP 核心：Skeleton、Blend Space、State Machine、惯性混合与 UE5 Thread-Safe 线程安全更新
- **Day 014** (`day014_montage_notifies_layering`): 动作战斗手感核心：Anim Montage、Slot 插槽、Section 连招分支、Anim Notify State 判定窗口与上下半身分层混合
- **Day 015** (`day015_root_motion_control_rig_ik`): 告别滑步与穿模：Root Motion、Motion Warping、Control Rig 脚部地形 IK 与 Aim Offset
- **Day 016** (`day016_ik_retargeting_and_motion_matching`): 跨骨骼重定向与次世代标杆：IK Rig / IK Retargeter 与 UE5 Motion Matching（动作匹配）如何终结庞大状态机

### 阶段 6：AI 决策、寻路感知与群体智能（Day 017 – Day 019）
- **Day 017** (`day017_navmesh_and_ai_perception`): AI 移动与感知闭环：AIController、Recast NavMesh / NavLink / NavModifier 与 AI Perception（视觉/听觉/伤害感知）
- **Day 018** (`day018_behavior_tree_vs_statetree`): AI 决策双引擎：Behavior Tree + Blackboard（Selector/Sequence/Decorator 打断）对比 UE5 新一代 StateTree
- **Day 019** (`day019_eqs_and_mass_entity`): 战术空间与万级人群：EQS（环境查询找掩体/风筝点）与 UE5 Mass Entity（ECS 面向数据框架）

### 阶段 7：材质渲染、次世代大世界、特效与音频（Day 020 – Day 025）
- **Day 020** (`day020_pbr_materials_instances_mpc`): PBR 物理材质与工程化：BaseColor/Metallic/Roughness/Normal、Master Material → Material Instance、动态材质与 MPC 全局参数
- **Day 021** (`day021_post_process_and_nanite`): 后处理与 Nanite 虚拟微多边形：Post Process Volume、Tonemapper、Nanite Cluster 剔除原理与适用边界
- **Day 022** (`day022_lumen_and_vsm`): Lumen 实时全局光照与 VSM 阴影：SDF、软硬件光追、漏光治理与 Virtual Shadow Maps 性能权衡
- **Day 023** (`day023_world_partition_pcg_landscape`): 大世界构建基座：World Partition 空间流送、OFPA、HLOD、Data Layers、Landscape 与 UE5 PCG 程序化生成
- **Day 024** (`day024_niagara_particle_system`): Niagara 粒子特效全解：System/Emitter/Module 管线、CPU vs GPU 粒子、Ribbon 刀光、碰撞事件回传与蓝图驱动
- **Day 025** (`day025_metasounds_and_sequencer`): 听觉与电影过场：MetaSounds 节点化程序音频（动态混音/物理脚步声）与 Sequencer 多机位实时过场衔接

### 阶段 8：数据持久化、异步流送与本地化（Day 026 – Day 028）
- **Day 026** (`day026_savegame_serialization_versioning`): SaveGame 存档系统深度设计：纯数据序列化、为何禁存 Actor 指针、异步读写与跨版本兼容迁移
- **Day 027** (`day027_async_loading_asset_manager_streaming`): 消灭卡顿的加载架构：软引用 + Async Load、StreamableManager、Asset Manager / Primary Asset 与 Level Streaming
- **Day 028** (`day028_string_types_localization_settings`): FName / FString / FText 内存本质、全球多语言本地化（Localization）与 GameUserSettings 画质/超分管理

---

## 第三层：UE C++、商业级 GAS 与多人联机（Day 029 – Day 039）

### 阶段 9：UE C++、反射系统（UHT）与垃圾回收（GC）（Day 029 – Day 032）
- **Day 029** (`day029_cpp_blueprint_hybrid_uht`): C++ 与蓝图混编边界 + UHT 反射魔法（UCLASS / USTRUCT / UENUM / UPROPERTY / UFUNCTION 核心说明符）
- **Day 030** (`day030_uobject_gc_and_smart_pointers`): UE 垃圾回收（GC）与内存安全：可达性分析、TObjectPtr、忘加 UPROPERTY 崩溃根因与非 UObject 智能指针（TSharedPtr/TUniquePtr）
- **Day 031** (`day031_cpp_delegates_and_containers`): C++ 委托全家族（单播/多播/动态多播）与 TArray / TMap / TSet 高频性能陷阱
- **Day 032** (`day032_modules_plugins_game_features`): 模块化与插件工程：.uproject、Build.cs、Module 加载阶段与 UE5 Game Feature Plugins 插件化架构

### 阶段 10：商业级技能与数值框架 —— GAS（Day 033 – Day 035）
- **Day 033** (`day033_gas_philosophy_tags_asc`): 为什么商业大作都用 GAS？GameplayTag 层级状态树与 AbilitySystemComponent（Character vs PlayerState 放置权衡）
- **Day 034** (`day034_attribute_set_and_gameplay_effect`): AttributeSet 数值计算（Base vs Current、钳制、ExecutionCalculation）与 GameplayEffect 数据驱动 Buff/堆叠/周期结算
- **Day 035** (`day035_gameplay_ability_tasks_cues`): GameplayAbility 激活/冷却/消耗/打断、AbilityTask 异步蒙太奇协同与 GameplayCue 表现解耦实战

### 阶段 11：多人联机网络架构（Networking & Replication）（Day 036 – Day 039）
- **Day 036** (`day036_cs_authority_and_net_roles`): C/S 权威铁律（Listen vs Dedicated）、Authority / Autonomous / Simulated 三态与各核心类在端上的存在矩阵
- **Day 037** (`day037_replication_repnotify_and_rpc`): 属性复制（RepNotify + COND_ 条件裁剪）vs RPC（Server / Client / Multicast）与 Ownership 所有权选型法则
- **Day 038** (`day038_net_relevancy_iris_and_prediction`): 网络相关性裁剪、Replication Graph / Iris 演进，以及 CharacterMovement 客户端预测与延迟纠偏
- **Day 039** (`day039_gas_multiplayer_prediction_lab`): GAS 多人联机预测（Prediction Key）与 4 人联机战斗同步架构实战复盘

---

## 第四层：底层三线程、性能剖析与工程化发布（Day 040 – Day 045）

### 阶段 12：渲染管线、性能调优、自动化工具与打包发布（Day 040 – Day 045）
- **Day 040** (`day040_three_threads_and_stat_triage`): UE 三线程心脏（Game → Render → RHI → GPU）与 `stat unit` / `stat scenerendering` 5 分钟定位 CPU vs GPU 瓶颈
- **Day 041** (`day041_unreal_insights_deep_profiling`): 官方剖析利器 Unreal Insights：追踪 CPU 函数耗时、GC 卡顿尖刺、Memory Insights 与加载阻塞
- **Day 042** (`day042_rendering_pipeline_and_gpu_opt`): 延迟渲染（G-Buffer）vs 前向渲染完整帧顺序 + GPU 优化（Shader Complexity、半透明过绘、Nanite/Lumen 调优）
- **Day 043** (`day043_cpu_memory_opt_and_hlsl_intro`): CPU 与内存专项（Tick 治理、对象池、ISM/HISM 合批、Texture Streaming Pool）+ HLSL / Custom Node 着色器认知
- **Day 044** (`day044_editor_automation_euw_python_ci`): 编辑器提效与工程门禁：Editor Utility Widget (EUW)、UE Python 资产批处理与 Functional Testing / Gauntlet 自动化测试
- **Day 045** (`day045_cooking_packaging_patching_graduation`): 打包发布全链路：Cooking、Zen Store / `.pak` / `.utoc`、Chunk 分包热更思路与 45 天 UE5 全栈毕业架构图
