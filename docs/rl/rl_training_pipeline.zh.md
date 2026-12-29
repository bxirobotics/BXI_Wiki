---
seo_title: "全身动作追踪训练管线：动捕重定向、数据清洗与 Sim2Sim 验证"
description: "面向自定义 URDF 人形或双足机器人的全身动作强化学习流程，覆盖模型资产转换、单目视频动捕、GMR 动作重定向、参考轨迹清洗、BeyondMimic 与 SuperMimic 训练及 MuJoCo Sim2Sim 验证。"
title: 全身动作追踪训练
---

# 全身动作追踪强化学习训练管线

本文面向基于自定义机器人 URDF 模型开展人形或双足全身动作模仿强化学习（RL）研发的工程团队，说明从模型资产派生、单目视频动捕、运动学重定向、参考轨迹清洗、策略训练到 CPU MuJoCo Sim2Sim 验证及 Sim2Real 部署衔接的端到端流程。本文以开源通用工具链与 BXI 控制框架为基准，不覆盖底层电机固件标定或特定商业动捕硬件校准。

- 在线视频动捕服务：[BXI 在线视频动捕](https://mocap.bxirobotics.com/)
- 动作重定向框架：[MelodyAI/GMR](https://github.com/MelodyAI/GMR)
- 单动作 RL 训练（BeyondMimic）：[HybridRobotics/whole_body_tracking](https://github.com/HybridRobotics/whole_body_tracking)
- 多动作 RL 训练（SuperMimic）：[HybridRobotics/supermimic](https://github.com/HybridRobotics/supermimic)
- Sim2Sim 与真机控制框架：[bxirobotics/bxi_controller_ros2](https://github.com/bxirobotics/bxi_controller_ros2)

!!! danger "先完成 Sim2Sim 闭环验证，严禁将未验证策略直接部署到真机"
    GPU 并行训练收敛不代表策略可在真实控制链路下稳定运行。关节顺序错位、观测坐标系偏差、控制周期抖动或动力学参数失配都会在真机上引发剧烈振荡或跌倒。

    所有自定义 URDF 策略必须先在独立 CPU MuJoCo 与 ROS 2 通信拓扑下完成 Sim2Sim 闭环验收；进入真机调试阶段时，必须配置物理保护龙门架与吊装保护绳，并确认急停装置可用。

## 适用环境

| 项目 | 要求 |
|---|---|
| 操作系统 | Ubuntu Linux（ROS 2 控制环境参考 [ELF3 运动控制开发指南](../elf3/developer/motioncontrol.md)） |
| 输入模型资产 | 自定义机器人 `URDF`（`.urdf`）及完整 3D 网格（`.stl` / `.obj`），包含真实质量、惯量与关节限位 |
| 动捕数据来源 | 单目 RGB 示范视频（推荐 1080p、恒定 30 FPS、`.mp4`），经 [mocap.bxirobotics.com](https://mocap.bxirobotics.com/) 导出 `.npz` |
| 重定向环境 | CPU 即可运行；`MelodyAI/GMR`（MuJoCo + Mink，Python 3.10 / Conda + `pip install -e .` 管理依赖），需合法授权的 SMPL-X 人体模型文件 |
| 策略训练硬件 | NVIDIA GPU 工作站；单动作路线需 Isaac Lab v2.1.0，多动作路线需 `mjlab` + MuJoCo Warp（`uv` 管理依赖） |
| Sim2Sim 验证环境 | Linux PC + ROS 2 + `bxi_ros2_pkg` + `bxi_controller_ros2`（CPU MuJoCo 节点与 ONNX 推理节点） |

## 总体流程

自定义 URDF 全身动作追踪策略的工程管线由 6 个顺序阶段组成。原始 `URDF` 作为唯一物理参数来源，需先派生下游所需的 `MJCF`（`.xml`）与 `USD`（`.usd`），再按“数据采集 -> 重定向 -> 数据清洗 -> 策略训练 -> Sim2Sim 验证”推进。

```mermaid
flowchart TD
    S0["1. 机器人模型资产准备 (URDF 转 MJCF .xml / USD .usd)"]
    S1["2. 单目 RGB 视频采集与在线动捕 (mocap.bxirobotics.com 导出 .npz)"]
    S2["3. 动作重定向 (MelodyAI/GMR 输出机器人 .pkl)"]
    S3["4. 数据清洗与物理可行性修正 (滤波 / 接地 / 自碰撞 / CoM / 脚滑)"]
    DEC{"5. 策略训练路线选型"}
    S4A["5.1 单动作训练 BeyondMimic (Isaac Lab v2.1.0 + RSL-RL PPO)"]
    S4B["5.2 多动作训练 SuperMimic (mjlab + MuJoCo Warp + BPTT)"]
    S5["6. Sim2Sim 闭环验证 (bxi_controller_ros2 + CPU MuJoCo + .onnx)"]
    REAL["Sim2Real 部署衔接 (切换 _hw 启动配置与硬件安全联锁)"]

    S0 --> S2
    S0 --> S4A
    S0 --> S4B
    S0 --> S5
    S1 --> S2 --> S3 --> DEC
    DEC -->|"单动作或首次闭环验证"| S4A
    DEC -->|"单策略覆盖多动作库"| S4B
    S4A --> S5
    S4B --> S5
    S5 --> REAL
```

1. **模型资产准备**：由同一份 `URDF` 同步派生 `MJCF`（`.xml`）与 `USD`（`.usd`），统一惯量、限位、碰撞体与 DOF 顺序。
2. **视频采集与在线动捕**：按单目三维姿态估计规范录制 RGB 示范视频，通过在线服务获取 3D 人体骨架 `.npz`。
3. **动作重定向**：使用开源 `GMR` 将人体动作映射至自定义机器人的 `MJCF` 运动学树，生成关节空间轨迹 `.pkl`。
4. **数据清洗与物理可行性修正**：消除跳变、悬空/穿地、自碰撞、静不稳定重心与支撑相脚滑等运动学缺陷。
5. **强化学习策略训练**：按单动作或多动作需求选择 BeyondMimic 或 SuperMimic 训练并导出 `.onnx` 策略。
6. **Sim2Sim 与 Sim2Real 衔接**：在 `bxi_controller_ros2` 中完成接口对齐与闭环仿真，验收通过后再切换 `_hw` 配置上真机。

## 1. 机器人模型资产准备

原始 `URDF` 仅作为统一数据源。下游的重定向引擎、GPU 训练仿真器与 CPU 验证仿真器依赖不同的模型描述格式，开工前需围绕同一套物理参数同步准备三类资产：

| 模型格式 | 适用模块与工具链 | 关键技术要求 |
|---|---|---|
| `URDF` + 3D 网格（`.urdf` / `.stl` / `.obj`） | 原始运动学与动力学定义源、`bxi_ros2_pkg/description/` | 连杆坐标系、视觉与碰撞网格路径规范，作为 `MJCF` 与 `USD` 的唯一物理参数来源 |
| `MJCF`（`.xml`） | `GMR` 重定向、`SuperMimic`（`mjlab` / MuJoCo Warp）训练、`bxi_controller_ros2` Sim2Sim 验证 | 根连杆（如 `pelvis` / `base_link`）必须声明浮动基座 `<freejoint/>`；准确配置执行器参数、IMU 站点与接触碰撞体 |
| `USD`（`.usd`） | `BeyondMimic`（Isaac Lab v2.1.0）训练 | 通过 Isaac Lab 官方 URDF 转换工具或 Isaac Sim GUI 生成，确保物理材质、关节驱动属性与碰撞层级完整保留 |

在进入重定向与训练前，必须完成以下 4 项前置工程核查：

1. **质量与惯性张量校验**：严禁使用占位质量或默认对角惯量。各连杆质量（`kg`）、质心偏移（`m`）与惯性张量须与真实机械装配或 CAD 计算值一致，且惯性矩阵满足正定性与三角不等式约束。质量分布失真会直接导致质心动力学偏离，引发 Sim2Real 失稳。
2. **关节限位、力矩上限与转子惯量（`armature`）**：机械位置限位（`rad`）、最大角速度（`rad/s`）及峰值/持续力矩上限（`N·m`）须严格对应实机结构与执行器规格。必须准确填写折算至关节输出轴的电机等效转子惯量 `armature`（`kg·m²`），该参数直接决定仿真动力学响应以及 BeyondMimic 中基于物理固有频率计算的 PD 增益。
3. **碰撞几何体完整性**：重点核查足底、小腿、大腿、骨盆、躯干及上肢碰撞体。优先使用简化几何原语（Box / Capsule / Cylinder）或规范凸分解网格构建碰撞体，保证足底接触平面平整无穿透，并能准确检出肢体间自碰撞。
4. **跨管线 DOF 关节顺序一致性**：开工前建立唯一的全局关节索引表，核对以下 4 个环节的关节排列顺序（不一致处必须编写显式重排映射）：
    - `GMR` 导出的 MJCF 深度优先遍历（DFS）关节顺序；
    - Isaac Lab（BeyondMimic）或 `mjlab`（SuperMimic）解析的 Articulation 关节顺序；
    - 导出 `.onnx` 策略网络的观测向量与动作输出维度顺序；
    - `bxi_controller_ros2` 底层接口下发至执行器的关节指令数组顺序。

!!! warning "仅视觉模型正常不代表动力学模型可用"
    在可视化窗口中看到机器人网格正确加载，不能证明质量、惯量、碰撞体或 `armature` 配置正确。建议在 MuJoCo 中先让机器人自由落体或在零力矩/高阻尼站立状态下运行数秒，确认足底接触稳定、无穿透炸飞、无非预期自碰撞后，再开展后续步骤。

## 2. 视频采集规范与在线动捕数据获取

单目 RGB 视频质量直接决定 3D 人体骨架估计精度与第 4 节数据清洗的工作量。采集前应严格按以下规范准备拍摄场地与机位。

### 2.1 视频采集规范

| 采集维度 | 推荐标准 | 禁忌与典型失效原因 |
|---|---|---|
| 机位与镜头 | 使用固定三脚架架设相机，保持机位静止与水平地平线；选用标准焦段无畸变镜头 | 手持跟拍、推拉变焦、云台摇移或使用超广角/鱼眼镜头，易引起地面法向量倾斜与深度估计漂移 |
| 分辨率与帧率 | 推荐 1080p、恒定 30 FPS 的 `.mp4` 视频；若使用 60 FPS 录制，应保持时间基稳定并规范降采样 | 低分辨率高压缩素材、可变帧率（VFR）录制或明显快门运动模糊 |
| 构图与视野留白 | 表演者自头顶至足底全程位于画面内，四周保留安全裕量，覆盖跳跃最高点与双臂完全伸展范围 | 足底、踝部或举起的手部移出画面边界，易触发末端位姿外推跳变 |
| 光照与背景 | 明亮、均匀的漫射照明；背景简洁无杂物且与人物服装形成高对比度 | 强逆光、锐利地面投影、镜面反射或高反光地板，干扰人体轮廓分割与地面高度估计 |
| 主体数量与着装 | 画面全程严格仅保留 1 名表演者；穿着贴身运动服装，清晰暴露肩、肘、髋、膝、踝关节点 | 背景出现无关人员导致目标 ID 切换；穿着宽松长袍、长风衣、裙装或与背景同色服装 |
| 遮挡与起止姿态 | 场地清空无障碍物；优先采用正面或斜正面机位，减少长时间纯侧面导致的肢体自遮挡；每段起止均保持自然中立站姿 | 桌椅、立柱遮挡下肢；动作起止处于走位状态或半途出画 |
| 单段时长与切分 | 单条视频控制在 5–30 秒，按“单视频单动作”切分录制 | 连续录制数分钟未剪辑复合素材，增加处理负载与分段清洗难度 |

### 2.2 在线动捕数据获取

访问 BXI 在线视频动捕服务 [https://mocap.bxirobotics.com/](https://mocap.bxirobotics.com/)，按以下顺序获取 3D 人体运动数据：

1. 打开 [https://mocap.bxirobotics.com/](https://mocap.bxirobotics.com/)。
2. 上传符合 2.1 节采集规范的单人全身 RGB 示范视频。
3. 等待云端完成三维人体骨架序列提取。
4. 下载生成的动捕数据文件（常见为 `.npz` 格式）。

!!! note "网页端操作与限制说明"
    平台具体的账号登录方式、页面按钮文案、任务队列状态及单次上传文件大小上限，请以 [https://mocap.bxirobotics.com/](https://mocap.bxirobotics.com/) 网页端实际显示为准。

### 2.3 导出 `.npz` 结构与坐标系核查

在将下载的 `.npz` 文件送入 `GMR` 前，先使用 Python 检查其键值、数组形状、帧率与坐标系约定：

```bash
# 检查导出 .npz 的键值、数组维度与帧率
python3 -c '
import numpy as np
d = np.load("motion.npz", allow_pickle=True)
for k in d.files:
    v = d[k]
    shape = getattr(v, "shape", None)
    dtype = getattr(v, "dtype", type(v))
    print(f"{k}: shape={shape}, dtype={dtype}")
'
```

行业通用的三维参数化人体骨架格式主要分为两类，接入下游前需明确区分：

- **SMPL-H 格式（52 关节）**：
    - `poses`：形状通常为 `(T, 52, 3)` 或展平后的 `(T, 156)`，表示每帧 52 个关节（1 根节点 + 21 身体关节 + 30 手指关节）的轴角旋转（单位：`rad`）；
    - `trans`：形状为 `(T, 3)`，表示世界坐标系下的根节点平移（单位：`m`），常见为 **Y-up** 坐标系；
    - `betas`：形状为 `(16,)` 或 `(1, 16)`，表示人体体型参数；
    - `mocap_framerate`：动捕帧率标量（例如 `30`）。
- **SMPL-X 格式（55 关节）**：
    - 常见分离键值包括 `root_orient`（根朝向）、`pose_body`（21 个身体关节姿态）、`trans`（根平移）等，在 `GMR` 下游管线中通常约定为 **Z-up** 坐标系。

## 3. 动作重定向（GMR）

动作重定向阶段使用开源框架 **GMR**（General Motion Retargeting，[MelodyAI/GMR](https://github.com/MelodyAI/GMR) | [arXiv:2510.02252](https://arxiv.org/abs/2510.02252)）。其核心实现基于 **MuJoCo** 与 **Mink** 微分逆运动学（CPU 即可实时求解），通过部位级非均匀局部缩放（Non-Uniform Local Scaling）与两阶段分层 IK（第一阶段对齐根节点、躯干与四肢宏观姿态，第二阶段细化足部与手部末端位姿），将人体骨架动作映射至目标机器人运动学树。`MelodyAI/GMR` 已内置 BXI `elf3` 模型资产与多格式 IK 配置，既可直接用于 ELF3，也可作为自定义机型接入的参考模板。

`MelodyAI/GMR` 原生支持以下输入格式：

- **SMPL-X / AMASS / OMOMO**（`.npz` / `.pkl`，入口脚本 `scripts/smplx_to_robot.py` 与批量脚本 `scripts/smplx_to_robot_dataset.py`；运行前需将合法授权的 SMPL-X 人体模型文件如 `SMPLX_NEUTRAL.pkl` 放置于 `assets/body_models/smplx/`）；
- **BVH**（LAFAN1、Nokov、SOMA 离线动捕数据经 `scripts/bvh_to_robot.py --format <lafan1|nokov|soma>`；Xsens 离线数据经 `scripts/xsens_bvh_to_robot.py`）；
- **FBX**（如 OptiTrack 数据，经 `third_party/poselib/fbx_importer.py` 转换为 `.pkl` 后由 `scripts/fbx_offline_to_robot.py` 重定向）。

!!! warning "接入 GMR 前先核对 SMPL-H 与 SMPL-X 键值及坐标系"
    `MelodyAI/GMR` 的 `load_smplx_file` 已兼容部分打包格式的 AMASS `.npz`（当文件包含 `trans`、`betas`、`gender` 且 `poses` 为二维 `(N, >=66)` 时，会自动拆分 `root_orient = poses[:, :3]`、`pose_body = poses[:, 3:66]` 并兼容 `mocap_framerate` 键名），但仍要求数据遵循 **Z-up** 坐标系。

    接入前请先核查从 `mocap.bxirobotics.com` 下载的 `.npz`。若文件为原始 Y-up SMPL-H（如三维 `(T, 52, 3)` 的 `poses`、缺少 `gender` 或处于 Y-up 坐标系），不要对 52 关节与 55 关节维度直接做粗暴截断或零填充，应先展平 `poses`、补齐必需键值并将全局朝向与平移由 Y-up 旋转变换至 Z-up；若任务涉及灵巧手关节，须执行标准的 SMPL-H 至 SMPL-X 拓扑转换。

### 3.1 自定义机器人接入四步流程

以下示例中的 `<your_robot>` 请替换为自定义机型小写标识（若目标机型为 BXI ELF3，可直接使用仓库内置的 `--robot elf3` 配置）。

1. **部署 MJCF 资产**：`GMR` 直接加载 MuJoCo `MJCF`（`.xml`）而非裸 URDF。将第 1 节验证通过的自定义机器人 `.xml`（确保根连杆包含 `<freejoint/>`，且关节限位与碰撞体准确）及网格文件放入 `assets/<your_robot>/`（可参考仓库内置的 `assets/elf3/xml/elf3.xml`）。

2. **创建并调优 IK 配置文件**：在 `general_motion_retargeting/ik_configs/` 目录下，复制构型最接近的模板（如 `smplx_to_elf3.json` 或 `smplx_to_g1.json`）并重命名为 `smplx_to_<your_robot>.json`，参照自定义 XML 修改以下关键字段：
    - `robot_root_name`：机器人 XML 根连杆名称（如 `"pelvis"`、`"torso_link"` 或 `"base_link"`）；`human_root_name` 保持 `"pelvis"`。
    - `human_height_assumption`（例如 `1.8`）、`human_scale_table` 与可选的 `root_horizontal_scale`（默认 `1.0`，将根节点水平 XY 位移缩放与骨盆 Z 轴高度缩放解耦）：按大腿、小腿、躯干、上臂、前臂等部位调节非均匀缩放系数，消除人机肢长比例差异引起的步幅异常或脚滑。
    - `use_ik_match_table1` / `use_ik_match_table2` 与 `ik_match_table1` / `ik_match_table2`：定义机器人连杆与人体关键部位的追踪规则，单条映射格式如下：

        ```text
        "robot_body_name": ["human_body_name", pos_weight, rot_weight, [x, y, z]_offset, [w, x, y, z]_quat_offset]
        ```

        其中 `[w, x, y, z]_quat_offset` 采用**标量在前（`wxyz`）**四元数约定，用于消除机器人连杆局部坐标轴与人体骨架轴向的初始偏差；若可视化中出现手臂或大腿向躯干内侧侵入，可通过 `[x, y, z]_offset` 增加外扩安全间隙。

3. **在 `params.py` 与入口脚本中注册机型**：编辑 `general_motion_retargeting/params.py`，将 `<your_robot>` 添加到以下四个字典，并在 `scripts/smplx_to_robot.py` 等入口脚本的 `--robot` 参数 `choices` 列表中补充 `<your_robot>`：
    - `ROBOT_XML_DICT`：指向 `assets/<your_robot>/` 中的 `.xml` 路径；
    - `IK_CONFIG_DICT`：在对应输入键（如 `"smplx"`、`"bvh_lafan1"`、`"bvh_soma"` 等）下登记步骤 2 的 JSON 路径；
    - `ROBOT_BASE_DICT`：填写机器人根连杆名称；
    - `VIEWER_CAM_DISTANCE_DICT`：设置 MuJoCo 预览窗口默认相机距离（如 `2.0` 或 `3.0`）。

4. **执行重定向并可视化检查**：在已执行 `pip install -e .` 的 Python 环境中运行以下命令，启动 MuJoCo 实时窗口预览并保存结果（将输入与输出路径替换为本机实际路径）：

    ```bash
    # 执行单条动作重定向并在 MuJoCo 窗口中按原速预览
    python scripts/smplx_to_robot.py \
      --smplx_file <input_motion.npz> \
      --robot <your_robot> \
      --save_path <output.pkl> \
      --rate_limit
    ```

    `scripts/smplx_to_robot.py` 默认开启逐帧人体足底接地对齐（可通过 `--ground_clearance` 调节离地余量，默认 `0.058` m，或传入 `--no_offset_to_ground` 关闭以保留跳跃腾空高度）。观察预览窗口中躯干朝向、四肢对齐度、足底高度与肢体间隙，迭代调整 `human_scale_table`、权重与偏移量，直至视觉上无明显扭曲或穿模。仓库同时提供 `scripts/motion_postprocess.py`（预览级质量诊断与平滑后处理）及 `scripts/batch_gmr_pkl_to_csv.py`（批量导出 BeyondMimic 所需 `.csv`）。

### 3.2 重定向输出 `.pkl` 字段与约定

`GMR` 导出的 `.pkl` 文件为 Python 字典，包含以下字段：

| 字段 | 形状 / 类型 | 物理含义与对接注意项 |
|---|---|---|
| `fps` | 标量 | 轨迹采样帧率（`Hz`） |
| `root_pos` | `(T, 3)` | 世界坐标系下根节点位置（`m`） |
| `root_rot` | `(T, 4)` | 世界坐标系下根节点旋转四元数；`smplx_to_robot.py` 与 `smplx_to_robot_dataset.py` 导出为 `xyzw`，其余脚本可能保留 `wxyz`，接入下游训练框架前必须显式核对分量顺序 |
| `dof_pos` | `(T, num_dof)` | 关节角轨迹（`rad`），按 MJCF 运动学树深度优先遍历（DFS）顺序排列 |
| `local_body_pos` / `link_body_list` | 可选数组 / 列表 | 各连杆局部位置与连杆名列表；批量数据集脚本通常会填充，单文件快速脚本中可能为 `None` |

## 4. 数据清洗与物理可行性修正

纯运动学重定向仅求解几何位姿逼近，不满足刚体动力学、地面摩擦与自碰撞约束。未经清洗的参考轨迹直接送入强化学习，会导致追踪奖励崩塌、执行器剧烈冲击或策略无法迁移至真机。在进入第 5 节训练前，应对重定向轨迹系统性地完成以下 5 类检测与修正。

| 序号 | 缺陷类别 | 典型表现与根因 | 对 RL 训练的破坏机制 |
|---|---|---|---|
| 1 | 轨迹平滑与跳变滤波 | 帧间高频微幅抖动，或由遮挡、IK 分支切换、四元数 `q` / `-q` 符号翻转引起的单帧瞬移 | 目标速度由有限差分 `Δq / Δt` 计算，单帧跳变会诱发极大目标角速度与力矩，触发动作变化率惩罚、执行器饱和或早停 |
| 2 | 接地高度与悬空/穿地修正 | 支撑相足底高于地面（悬空）或足底/踝部几何体穿入 `z = 0` 以下（穿地） | 悬空目标物理上不可达，易诱发异常踮跳；穿地目标在接触求解时激发巨大法向排斥冲量，导致机器人弹起或倾覆 |
| 3 | 自碰撞检测与避让 | 手部/前臂侵入骨盆或胸腔，或左右大腿/膝盖相互穿透（机器人外壳与模组通常较人体粗壮） | 物理引擎施加刚体排斥力或触发自碰撞早停，参考轨迹要求肢体穿模会导致关节卡滞与持续摔倒 |
| 4 | 支撑脚质心（CoM / ZMP）平衡性修正 | 单足支撑、慢速下蹲或定格姿态下，质心投影落于支撑脚多边形之外且无匹配动量补偿 | 动力学仿真中静不稳定参考必然导致倾倒，造成高频早停、策略难以收敛或产生非预期恢复性迈步 |
| 5 | 支撑相脚滑抑制与触地锚定 | 承重支撑脚在地面发生明显水平漂移（源于单目根平移漂移或人机腿长比例失配） | 真实地面存在静/动摩擦约束，压地同时要求侧滑会引发足底粘滞绊倒或习得微跳拖行步态，破坏 Sim2Real |

### 4.1 逐项工程修正方法

1. **轨迹平滑与跳变滤波**：
    - 先执行四元数符号连续性修正（当相邻帧点积 `dot(q_t, q_{t-1}) < 0` 时对 `q_t` 取反）与关节角相位解缠（unwrap）。
    - 基于角速度阈值或中值滤波检测单帧离群异常点（outliers），使用邻域插值替换。
    - 对平移与关节角施加零相位低通滤波（如 Savitzky-Golay 或 Butterworth `filtfilt`），对旋转分量使用 SLERP 或指数映射（exp-map）平滑。注意控制截止频率，避免抹平迈步、急停等锐利动态特征。

2. **接地高度与悬空/穿地修正**：
    - 加载目标机器人模型对整段轨迹逐帧运行正运动学（FK），计算每帧足底最低碰撞几何体的高度 `z_min(t)`。
    - 对全程存在单脚或双脚触地的动作，通过全局常数偏置或按支撑相分段平滑插值修正 `root_pos[:, 2]`，使支撑脚稳健贴合 `z = 0`。
    - 对包含真实双脚离地腾空（如跳跃）的动作，须先检测腾空区间并保留该区间原始离地高度，避免将空中阶段误压回地面。

3. **自碰撞检测与避让**：
    - 优先返回 `GMR` 调整 `human_scale_table` 并在 `ik_configs` 中为易碰撞连杆增加外扩 `[x, y, z]_offset` 安全间隙，从上游消除系统性穿模。
    - 在 IK 或后处理优化阶段开启自碰撞避让约束。
    - 编写 MuJoCo FK 逐帧碰撞扫描脚本遍历全部帧，输出所有碰撞时间段与碰撞连杆对，定向微调局部关节角或裁剪不可修复片段。

4. **支撑脚质心（CoM / ZMP）平衡性修正**：
    - 依据 URDF / MJCF 真实连杆质量与惯量通过 FK 计算机器人真实质心（CoM），对准静态动作核查 CoM 水平投影、对动态动作核查 ZMP 或 Capture Point 是否位于支撑脚多边形内。
    - 校正单目视频动捕可能引入的全局平面俯仰/滚转倾斜漂移（pitch / roll drift）。
    - 对 `root_pos` 与躯干倾角施加平滑优化将 CoM 拉回支撑区域；对明显超出硬件质量分布与关节力矩包络的极限动作，应予以剔除或重新采集。

5. **支撑相脚滑抑制与触地锚定**：
    - 先在 `GMR` 中精调下肢 `human_scale_table` 缩放系数，消除大部分步幅与腿长失配引起的滑动。
    - 使用“足底高度接近 `z = 0` 且足底水平速度低于阈值”的双重判据自动识别支撑触地区间。
    - 在支撑区间内将支撑脚目标位置 `(x, y, z)` 锚定至触地瞬间坐标（在触地与离地边界施加平滑混合过渡），再重解下肢 IK 及根节点水平轨迹，使支撑脚在承重期稳固贴地。

## 5. 强化学习策略训练

完成参考轨迹清洗后，根据动作数量、算力资源与首次落地的成熟度要求，在 **BeyondMimic** 与 **SuperMimic** 两条开源路线中进行选型：

| 对比维度 | 路线 A：BeyondMimic（单动作优先） | 路线 B：SuperMimic（多动作通用策略） |
|---|---|---|
| 典型适用场景 | 单一核心动作或少量独立演示动作（如特定舞蹈、高动态动作、首次闭环验证） | 单一策略覆盖数十至上千段异构动作的通用全身运动控制 |
| 官方开源仓库 | 训练：[HybridRobotics/whole_body_tracking](https://github.com/HybridRobotics/whole_body_tracking)（已归档只读）；C++ 部署参考：[HybridRobotics/motion_tracking_controller](https://github.com/HybridRobotics/motion_tracking_controller) | 训练：[HybridRobotics/supermimic](https://github.com/HybridRobotics/supermimic)（Apache-2.0，需同级克隆 [HybridRobotics/mjlab_research](https://github.com/HybridRobotics/mjlab_research)）；底层框架：[mujocolab/mjlab](https://github.com/mujocolab/mjlab) |
| 仿真器与算法栈 | Isaac Lab v2.1.0 + RSL-RL（PPO）无模型强化学习 | `mjlab` + MuJoCo Warp（无 Omniverse 依赖，原生 `MjModel` / `MjData`）；联合训练单一可微世界模型，通过短视野 BPTT 解析梯度优化策略 |
| 训练效率与物理域特性 | 单动作追踪精度与收敛稳定性高；导出 `.onnx` 内嵌完整控制元数据，下游对接成本低 | 论文报告相比大规模无模型基线 GPU 算力消耗降低超 1,000 倍，单卡数分钟至约 3 小时可完成大型动作库（如 LAFAN1 / BONES-SEED）训练；与 CPU MuJoCo 同源，物理域差异更小 |
| 工程成熟度建议 | 生态与排障资料完善，**首次打通自定义 URDF 的 Sim2Real 闭环建议优先采用** | 较新开源代码库，自定义机型开箱模板较少，需具备 MuJoCo / `mjlab` 二次开发能力（可参考社区项目 [CuboiLeo/SuperMimic-Reproduced](https://github.com/CuboiLeo/SuperMimic-Reproduced) 与 [miao-org/awesome-supermimic](https://github.com/miao-org/awesome-supermimic)） |

### 5.1 单动作训练：BeyondMimic

BeyondMimic 基于 **Isaac Lab v2.1.0**。克隆 `HybridRobotics/whole_body_tracking` 时须置于 Isaac Lab 目录之外，并在 Isaac Lab 对应的 Python 环境中以可编辑模式安装：

```bash
# 在 whole_body_tracking 仓库根目录执行可编辑安装
python -m pip install -e source/whole_body_tracking
```

将默认 G1 机型替换为自定义 URDF 机器人需完成以下 5 个步骤：

1. **转换参考动作并上传 W&B Registry**：将第 4 节清洗后的轨迹转换为 BeyondMimic 约定的广义坐标 `.csv`（Unitree / LAFAN1 规范），严格核对其关节列顺序与目标机器人在 Isaac Lab 中的 Articulation 关节顺序一致。运行以下脚本利用 Isaac Lab 正运动学解算各连杆最大坐标并上传 `.npz` 至 Weights & Biases Registry（`wandb-registry-motions`）：

    ```bash
    # 将广义坐标 CSV 经 Isaac Lab FK 转换为最大坐标 NPZ 并上传至 W&B Registry
    python scripts/csv_to_npz.py \
      --input_file {motion_name}.csv \
      --input_fps 30 \
      --output_name {motion_name} \
      --headless
    ```

2. **转换机器人资产（URDF 转 USD）**：将自定义 URDF 与 3D 网格放置于 `source/whole_body_tracking/whole_body_tracking/assets/<robot_name>/`，使用 Isaac Lab 官方 URDF 转换工具或 Isaac Sim GUI 生成 `.usd` 文件。

3. **编写机器人配置（仿照 `g1.py`）**：在 `source/whole_body_tracking/whole_body_tracking/robots/` 目录下参照 `g1.py` 创建 `<robot>.py`，配置 `ArticulationCfg`（指向自定义 `.usd` 或 URDF）、`default_joint_pos`、关节与力矩限位、电机 `armature`、`action_scale` 以及 PD 增益。推荐沿用 `g1.py` 中基于物理固有频率 `NATURAL_FREQ` 与阻尼比 `DAMPING_RATIO` 的参数化 PD 计算方式：

    ```text
    stiffness = armature × NATURAL_FREQ²
    damping   = 2 × DAMPING_RATIO × armature × NATURAL_FREQ
    ```

4. **适配任务与 MDP 配置**：修改 `tasks/tracking/config/<robot>/flat_env_cfg.py`、`tasks/tracking/tracking_env_cfg.py` 及 `tasks/tracking/mdp/{commands,observations,rewards,terminations,events}.py`：
    - 将 `scene.robot` 替换为自定义机器人配置，并注册新的 Gym 任务 ID（例如 `Tracking-Flat-<Robot>-v0`）；
    - 显式配置 `anchor_body_name`（如骨盆或躯干连杆，用作局部参考系以消除 Sim2Real 全局位置漂移）与 `body_names`（重点追踪的全身关键连杆集合）；
    - 结合目标机型动力学特性核查观测空间（`observations.py`）、连杆位姿/速度追踪与动作平滑奖励（`rewards.py`）、跌倒/倾角/追踪误差早停条件（`terminations.py`）、自适应采样与初始状态随机化（`commands.py`）以及域随机化（`events.py`）。

5. **启动训练、回放验收并导出 ONNX**：

    ```bash
    # 启动无头 PPO 训练（将占位符替换为实际任务 ID、W&B 组织名与动作名）
    python scripts/rsl_rl/train.py \
      --task=<TASK_ID> \
      --registry_name=<org>/wandb-registry-motions/<motion> \
      --headless \
      --logger wandb

    # 训练完成后执行仿真回放验收
    python scripts/rsl_rl/play.py \
      --task=<TASK_ID> \
      --wandb_path=<run>
    ```

    验收通过后，通过 `source/whole_body_tracking/whole_body_tracking/utils/exporter.py`（`attach_onnx_metadata`）导出 `.onnx` 文件。该文件内嵌关节顺序、PD 增益、`action_scale`、`anchor_body_name`、`body_names` 与观测/动作维度等元数据，且 `forward()` 可直接输出参考动作帧，供下游控制器（如 `motion_tracking_controller` 或 `bxi_controller_ros2`）读取或交叉校验。

!!! note "URDF 转 USD 工具路径随版本变化"
    Isaac Lab 不同版本的 URDF 转换脚本路径存在差异，请以本机安装的 Isaac Lab v2.1.0 官方文档或 Isaac Sim GUI 导入向导为准，不要照搬旧版本路径。

### 5.2 多动作训练：SuperMimic

SuperMimic（[arXiv:2610.28480](https://arxiv.org/abs/2610.28480) | [项目主页](https://supermimic.github.io/)）基于 `mjlab` 与 MuJoCo Warp 构建，无需安装 Isaac Sim 或 Omniverse。

1. **准备源码与依赖环境**：克隆 [HybridRobotics/supermimic](https://github.com/HybridRobotics/supermimic)，并在其**同级目录**下克隆 [HybridRobotics/mjlab_research](https://github.com/HybridRobotics/mjlab_research)，使用 `uv` 同步 Python 环境。

2. **接入自定义机器人 MJCF 与任务配置**：将第 1 节验证通过的 MJCF `.xml`（含完整惯量、碰撞体、关节限位、`armature`/阻尼及 PD 执行器定义）接入 `mjlab` / `supermimic`，参照官方 G1 模板任务 `SuperMimic-GenCoord-G1`（广义坐标追踪）与 `SuperMimic-MaxCoord-G1`（最大坐标追踪）建立自定义机器人与任务配置。

3. **准备多动作 `.npz` 数据集**：通过第 3–4 节的 `GMR` 批量重定向与数据清洗流程，将多段动作按目标机器人统一 DOF 顺序整理为 `.npz` 动作库。

4. **运行训练与回放验收**：

    ```bash
    # 启动单卡多动作训练（替换为实际 GPU 编号、任务 ID 与运行描述）
    CUDA_VISIBLE_DEVICES=<GPU_ID> uv run src/supermimic/scripts/train.py \
      <TASK_ID> \
      --runner.run_name <description>

    # 使用 W&B 运行路径执行仿真回放验收
    uv run src/supermimic/scripts/play.py \
      <TASK_ID> \
      --wandb-path <RUN_PATH>
    ```

5. **导出部署权重**：将收敛策略导出为 `.onnx` 或 checkpoint，进入第 6 节开展独立 CPU MuJoCo Sim2Sim 验证。

!!! note "自定义机型路径与本地数据集参数以源码为准"
    `HybridRobotics/supermimic` 仍在快速演进，不同提交版本与社区分支中针对自定义机型的内部配置文件路径及本地 `.npz` 数据集命令行传参标志可能存在差异。配置前请直接查阅所克隆仓库的 README 与 `src/supermimic/` 源码。

## 6. Sim2Sim 仿真验证与 Sim2Real 部署衔接

BXI 提供面向 Sim2Sim 验证与真机部署统一代码库的 ROS 2 控制框架 [bxirobotics/bxi_controller_ros2](https://github.com/bxirobotics/bxi_controller_ros2)（配套基础 ROS 2 包 `bxi_ros2_pkg`）。如果完全沿用 BeyondMimic 官方 C++ 部署链，也可参考其基于 ROS 2 Jazzy 与 [legged_control2](https://qiayuanl.github.io/legged_control2_doc/) 的 [HybridRobotics/motion_tracking_controller](https://github.com/HybridRobotics/motion_tracking_controller)。

### 6.1 工作空间与核心模块布局

`bxi_controller_ros2` 与配套 `bxi_ros2_pkg` 的模块职责划分如下：

```text
bxi_ros2_pkg / bxi_controller_ros2
├── description/              # URDF、MuJoCo MJCF (.xml) 与 3D 网格资产（如 elf3_dof29、elf3_dof31）
├── mujoco/                   # 基于 ROS 2 的 CPU MuJoCo 物理仿真节点（承载 Sim2Sim）
├── communication/            # 自定义 ROS 2 消息 (.msg)：关节状态、IMU、足底接触力与执行器指令
├── hardware/                 # 真机硬件驱动节点（含 hardware_arm；经 udev 规则如 /dev/ttyIMU 交互）
├── remote_controller/        # 遥操作输入节点（手柄 /dev/input/js0 或键盘，仿真与真机接口一致）
└── src/
    └── bxi_example_py_elf3/  # Python RL 推理节点参考包（.onnx 放于 policy/ 目录；亦支持 C++ 节点）
```

### 6.2 自定义 MJCF 与 `.onnx` 策略接入

1. **部署自定义机器人描述文件**：将与训练模型严格一致的 MJCF `.xml`、URDF 与 3D 网格文件放置于 `description/`，并参照仓库现有 launch 文件配置 `mujoco` 仿真节点加载自定义 `.xml`。
2. **创建自定义策略包并加载 `.onnx`**：复制 `src/bxi_example_py_elf3` 模板并重命名为自定义机型策略包，将第 5 节导出的 `.onnx` 文件放入 `policy/` 目录，参照 `communication/` 消息定义与 `bxi_example_py_elf3` 源码完成传感器订阅与执行器指令发布适配。

!!! note "Launch 参数名与自定义消息字段以仓库源码为准"
    将 `mujoco` 仿真节点指向自定义 `.xml` 的具体 launch 参数名，以及 `communication/` 中自定义 `.msg` 的精确字段名，随 `bxi_ros2_pkg` 与 `bxi_controller_ros2` 版本演进可能调整。集成前请直接核对本机克隆仓库的 launch 文件与 `src/bxi_example_py_elf3` 源码。

### 6.3 启动前五项核心接口对齐核查

策略加载运行前，必须逐项核对以下 5 项接口一致性，全部确认后再启动仿真：

1. **关节顺序映射**：下发至底层执行器的关节数组顺序必须与机器人模型及训练代码 100% 一致；关节顺序错位是 Sim2Sim 与真机部署中最常见的高危故障源。
2. **观测向量一致性**：逐维核对观测元素的排列顺序、局部/全局坐标系定义、物理单位（`rad`、`rad/s`、`m/s²`）、历史帧堆叠长度与缩放系数，确保与训练环境完全一致。
3. **控制参数与闭环频率**：确认 `Kp`、`Kd`、`default_joint_pos`、`action_scale` 以及控制频率（如 `50 Hz`）与训练配置一致；若策略来自 BeyondMimic，应直接解析 `.onnx` 内嵌元数据执行交叉校验。
4. **参考相位与指令接口**：确认动作追踪相位输入或遥控指令张量格式符合策略输入定义。
5. **仿真虚拟悬挂解除**：MuJoCo 仿真启动初期默认通过虚拟悬挂将机器人悬空，系统初始化稳定后须下发解除悬挂指令使机器人平稳落地，再切入 RL 动作策略。

### 6.4 启动 Sim2Sim 与运行时监控

启动不带 `_hw` 后缀的仿真 launch 文件（话题命名空间前缀为 `simulation/`）。以下以官方 `bxi_example_py_elf3` 为例，接入自定义机器人时替换为对应的包名与 launch 文件名：

```bash
# 加载 ROS 2 与工作空间环境（按本机实际路径调整）
source /opt/ros/humble/setup.bash
source /opt/bxi/bxi_ros2_pkg/setup.bash
source ./install/setup.bash

# 启动 MuJoCo Sim2Sim 仿真与 RL 策略节点（不带 _hw 后缀）
ros2 launch bxi_example_py_elf3 example_dance.launch.py
```

通过 `remote_controller` 下发触发指令后，在 MuJoCo 视图与终端日志中重点观察三项指标：

- 静态站立与动态动作切换期间的平衡稳定性与动作追踪还原度；
- 关节位置、角速度与输出力矩是否接近或持续触发限位；
- 实时性能统计：监控 `control_runtime` 单周期计算耗时、控制线程 **P99 唤醒延迟（P99 wakeup latency）** 及 `/proc/stat` CPU 占用率，确认控制周期稳定无明显抖动。

### 6.5 Sim2Real 部署衔接与内置安全机制

`bxi_controller_ros2` 采用仿真与真机统一代码库架构。Sim2Sim 验收通过后，无需重写 RL 控制逻辑，只需切换为带 `_hw` 后缀的启动文件（例如 `example_dance_hw.launch.py` / `example_walk_hw.launch.py`），话题命名空间将自动由 `simulation/` 切换为 `hardware/`。

开展真机调试前，必须核对以下三项仿真与真机差异以及三项内置硬件安全联锁机制：

| 类别 | 机制 / 项目 | 仿真与真机行为差异及工程约束 |
|---|---|---|
| Sim-vs-Real 差异 | 虚拟悬挂（Virtual Suspension） | 仅在 MuJoCo 仿真中生效，真机环境下会被忽略；真机测试必须配备物理安全龙门架与保护绳 |
| Sim-vs-Real 差异 | 全局里程计（`odom` / `odm`） | MuJoCo 仿真中提供该话题以辅助早期调试，但真机硬件不提供；面向真机部署的策略严禁依赖全局里程计作为观测输入 |
| Sim-vs-Real 差异 | 足底接触力（`touch_sensor`） | MuJoCo 中输出真实物理接触力数值，真机端仅为粗略估计值；策略设计应避免对精确足底力幅值强耦合 |
| 硬件安全保护 | 通信看门狗（Comm Watchdog） | 连续超过 `100 ms` 未收到有效控制指令时自动失能全部电机，恢复运行前须重新初始化 |
| 硬件安全保护 | 异常错误计数器（Error Counter） | 阈值 `1000` 触发停机；单次检测超速累计 `+50`，超力矩累计 `+100`，每收到一帧正常电机反馈递减 `-1`（下限为 `0`），达到 `1000` 立即失能电机 |
| 硬件安全保护 | 位置限位保护（Position Limits） | 触发关节位置限位时不累加错误计数器，底层驱动直接阻断向超限方向的进一步运动，同时允许电机向安全限位区间内部回退 |

## 验收检查

按“模型资产 -> 重定向与清洗 -> 训练回放 -> Sim2Sim 闭环 -> 实时性与安全边界”的顺序逐项验收：

1. 自定义机器人的 `URDF`、`MJCF`（`.xml`）与 `USD`（`.usd`）物理参数一致，在 MuJoCo 中自由站立与接触稳定，无穿透或非预期自碰撞。
2. 导出 `.npz` 的键值、帧率与坐标系已核验，经 `GMR` 重定向后的 `.pkl` 在 MuJoCo 预览中四肢对齐、无轴向反转或明显穿模。
3. 清洗后的参考轨迹通过 5 项物理核查：无单帧跳变与四元数符号翻转、支撑脚贴合 `z = 0` 且不穿地、无自碰撞帧、CoM / ZMP 满足平衡包络、支撑相无明显脚滑。
4. 策略训练曲线收敛，在训练仿真器 `play.py` 回放中能连续完整执行目标动作且不触发早停。
5. 导出 `.onnx` 接入 `bxi_controller_ros2` 的 CPU MuJoCo Sim2Sim 后，关节顺序、观测向量、`Kp`/`Kd` 与控制频率全部核验一致；解除虚拟悬挂后能稳定落地并完整复现动作，关节力矩与速度在安全包络内。
6. 运行期间 `control_runtime` 单周期耗时远小于控制周期，P99 唤醒延迟平稳无尖峰，且策略观测空间不含全局里程计（`odom`）依赖。

## 常见问题

### 重定向后肢体扭曲、手臂穿胸或步幅明显失真

先在 `GMR` 预览阶段定位，不要直接带缺陷进入 RL 训练：

- 检查 `.npz` 输入是否为 Y-up 坐标系的 SMPL-H 数据；若未完成 Y-up 至 Z-up 变换与键值映射，根朝向与四肢会出现整体错位。
- 检查 `ik_configs/smplx_to_<your_robot>.json` 中各连杆的 `[w, x, y, z]_quat_offset`（注意标量在前 `wxyz`），修正机器人连杆局部轴与人体骨架轴向偏差。
- 调整 `human_scale_table` 匹配目标机器人腿长与臂长，并为手臂、大腿等易碰撞连杆增加外扩 `[x, y, z]_offset` 安全间隙。

### 强化学习训练难以收敛、频繁早停或出现异常踮跳

| 现象 | 常见原因与排查操作 |
|---|---|
| 回合初期即触发早停或机器人瞬间倒地 | 核查 `.csv`/`.npz` 参考动作与训练环境 Articulation 的 DOF 顺序是否一致；核查 `root_rot` 四元数 `wxyz` / `xyzw` 约定是否错位；检查单足或静止动作的 CoM 是否落于支撑多边形之外 |
| 机器人剧烈抖动、踢腿或力矩持续饱和 | 检查参考轨迹是否存在未滤波的单帧尖峰或四元数符号翻转；核对 `armature` 与 PD 增益（`stiffness`/`damping`）是否过大 |
| 机器人学习出踮跳、拖脚或离地浮空步态 | 检查参考轨迹是否存在支撑脚悬空、穿地或支撑相脚滑，按第 4 节完成接地修正与触地锚定后再重训 |
| 动作追踪过程中全局位置持续漂移 | 确认 BeyondMimic 中已正确配置 `anchor_body_name` 局部参考系，并检查观测空间是否混入全局位置误差 |

### GPU 训练回放正常，但 CPU MuJoCo Sim2Sim 立即失稳

不要盲目加大训练域随机化，优先按以下顺序核对部署接口：

1. **核对关节映射与符号方向**：逐关节发送小幅静态位置测试目标，确认每个关节索引与正方向在训练环境与 `bxi_controller_ros2` 中完全一致。
2. **核对控制参数与观测缩放**：对照 `.onnx` 元数据或训练配置，核查 `Kp`、`Kd`、`default_joint_pos`、`action_scale`、控制频率以及观测各维度的单位与缩放因子。
3. **核对物理引擎与模型差异**：确认 Sim2Sim 使用的 `MJCF` `.xml` 与训练模型在质量、质心、`armature`、关节阻尼和足底碰撞几何体上保持一致。
4. **核对控制实时性与初始化时序**：检查 `control_runtime`、P99 唤醒延迟与 CPU 占用率，确认未发生严重超时，且已完成虚拟悬挂解除后再切入 RL 策略。

### 切换 `_hw` 真机测试时电机失能或无法响应

- 检查控制节点发布周期与通信链路延迟，确认未触发 `100 ms` 通信看门狗超时。
- 查看驱动日志是否触发错误计数器上限（`1000`），排查是否存在瞬时超速（`+50`）或超力矩（`+100`）；必要时降低动作幅度或下调 `Kp`/`Kd` 重新在 Sim2Sim 验证。
- 确认真机策略未订阅仅在仿真中存在的 `odom` 话题，且不依赖精确的 `touch_sensor` 接触力数值。

## 参考资料

- [BXI 在线视频动捕服务](https://mocap.bxirobotics.com/)
- [GMR 动作重定向仓库（MelodyAI/GMR）](https://github.com/MelodyAI/GMR)
- [BeyondMimic 训练仓库（HybridRobotics/whole_body_tracking）](https://github.com/HybridRobotics/whole_body_tracking)
- [BeyondMimic C++ 部署仓库（HybridRobotics/motion_tracking_controller）](https://github.com/HybridRobotics/motion_tracking_controller)
- [SuperMimic 训练仓库（HybridRobotics/supermimic）](https://github.com/HybridRobotics/supermimic)
- [SuperMimic 配套仓库（HybridRobotics/mjlab_research）](https://github.com/HybridRobotics/mjlab_research)
- [mjlab 框架仓库（mujocolab/mjlab）](https://github.com/mujocolab/mjlab)
- [BXI ROS 2 控制框架（bxirobotics/bxi_controller_ros2）](https://github.com/bxirobotics/bxi_controller_ros2)
- [ELF3 运动控制开发指南](../elf3/developer/motioncontrol.md)
- [ELF3 安全须知及安全准则](../elf3/safty.md)
- [Sonic 真机/仿真遥操](../software/sonic.md)
