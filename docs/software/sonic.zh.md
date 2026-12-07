---
seo_title: "ELF3 Sonic 全身遥操作：MuJoCo 仿真、真机启动与 PICO 校准"
description: "分别介绍 ELF3 Sonic 的 MuJoCo 仿真与真机启动、PICO 全身追踪和校准，明确键盘映射、XRoboToolkit Service 管理、实时跟随验收与故障排查。"
title: Sonic 真机/仿真遥操
---

# Sonic 真机/仿真遥操

本文档介绍如何使用 PICO 对 ELF3 进行 Sonic 全身遥操。请先选择运行目标：

- PC / MuJoCo 仿真：完成部署准备后，按 [PC / MuJoCo 仿真启动](#pc-mujoco) 操作。
- 真实机器人：完成部署准备后，按 [真机：进入 Sonic 就绪状态](#hardware-sonic) 操作。

两种启动流程分别使用仿真和硬件控制入口。验证仿真时只启动仿真入口，不要再启动硬件 launch。本文的键盘操作以主工程默认 `xbox_default.yaml` 为准；现场自定义映射需以实际配置为准。

- 运动控制仓库：[bxi_rl_controller_ros2_example](https://github.com/bxirobotics/bxi_rl_controller_ros2_example)
- Sonic Mod 仓库：[com.bxi.sonic](https://github.com/konodoki/com.bxi.sonic)
- PICO 客户端：[XRoboToolkit-PICO-1.1.1.apk](https://github.com/XR-Robotics/XRoboToolkit-Unity-Client/releases/download/v1.1.1/XRoboToolkit-PICO-1.1.1.apk)

!!! warning "安全提示"
    全身遥操会同时驱动机器人的腿部、躯干和双臂，操作不当可能导致机器人失稳或与周围人员、物体发生碰撞。首次使用前应清空机器人和操作者周围的活动区域，确认急停装置可用，并安排人员在机器人旁保护。

    操作者应从幅度小、速度慢的动作开始，避免跳跃、快速转身、单脚站立以及超过机器人关节活动范围的动作。机器人出现抖动、姿态异常或失稳趋势时，应立即停止跟随；必要时按下急停按钮。

## 适用环境

| 项目 | 要求 |
|---|---|
| 运行目标 | PC 上的 ELF3 MuJoCo 仿真，或真实 ELF3；选择一种控制入口 |
| 控制工程 | 源码部署：`~/bxi_ws/bxi_rl_controller_ros2_example`；预编译 / App 部署：`/opt/bxi/bxi_rl_controller_ros2_example`；PC 仿真使用实际部署目录 |
| 输入设备 | PC 仿真使用键盘；真机使用机器人遥控器或配套 App；人体动作来自 PICO 头显及左右手柄 |
| 体感设备 | 2 个腿部体感追踪器 |
| PICO 应用 | XRoboToolkit-PICO 1.1.1 |
| 网络与供电 | PICO 与运行 Sonic 的主机位于同一局域网且可通信；头显、手柄和追踪器电量充足 |

## 选择工程目录

请根据控制工程的部署方式选择对应目录。Sonic Mod 不要放入 App 工程目录或其 `private_git_mods`，而应安装到独立目录 `/opt/bxi/mods`；该目录不属于 App 下载包，App 更新时不会被覆盖。

!!! warning "旧项目迁移"
    部分旧版本工程已经在 `src/bxi_example_py_elf3/mods` 或 `private_git_mods` 内置了 Sonic。如果该旧副本和 `/opt/bxi/mods/com.bxi.sonic` 同时被扫描，运行时会发现重复的 Mod ID `com.bxi.sonic` 并拒绝启动。迁移前请先确认旧副本位置；建议先备份，再将旧副本移出扫描目录，然后只保留 `/opt/bxi/mods/com.bxi.sonic`：

    ```bash
    mv ~/bxi_ws/bxi_rl_controller_ros2_example/src/bxi_example_py_elf3/mods/private_git_mods/com.bxi.sonic \
      ~/bxi_ws/bxi_rl_controller_ros2_example/com.bxi.sonic.backup
    ```

    App 工程中的旧副本也应采用同样方式处理。不要在两个位置各保留一份可扫描的 Sonic。

| 启动方式 | 工程目录 | 编译要求 |
|---|---|---|
| 机器人手柄启动 | `~/bxi_ws/bxi_rl_controller_ros2_example` | 源码目录；Mod 安装到 `/opt/bxi/mods`，更新 Mod 后重新编译。 |
| App 启动 | `/opt/bxi/bxi_rl_controller_ros2_example` | App 自动下载的预编译目录；Mod 仍从 `/opt/bxi/mods` 加载，不需要手动重新编译。 |

下面命令中的工程路径应替换为与你的启动方式对应的目录。Sonic Mod 必须克隆到独立目录 `/opt/bxi/mods/com.bxi.sonic`。

## 部署准备（仿真和真机通用）

### 运行前：准备 ROS 2 二进制包 {#ros2-runtime}

控制工程依赖 [bxi_ros2_pkg](https://github.com/bxirobotics/bxi_ros2_pkg) 提供的 ROS 2 二进制包。先确认已安装 ROS 2 Humble，并使用与本机架构、驱动版本匹配的二进制包。仅在 `/opt/bxi/bxi_ros2_pkg` 尚不存在的首次部署中执行：

```bash
sudo mkdir -p /opt/bxi
sudo git clone https://github.com/bxirobotics/bxi_ros2_pkg.git /opt/bxi/bxi_ros2_pkg
```

已有部署按对应版本的升级流程维护，不要覆盖现有目录。然后加载基础环境并确认包可见：

```bash
source /opt/ros/humble/setup.bash
source /opt/bxi/bxi_ros2_pkg/setup.bash
ros2 pkg prefix communication
```

命令应返回 `communication` 包的安装路径。每个新终端都需要先加载这两层环境，再加载下方控制工程的 `install/setup.bash`。任一步报错时先解决该错误，再继续启动。

### 0. 克隆 Sonic Mod

Sonic Mod 独立维护在单独的仓库中。首次部署时，将其克隆到独立的 `/opt/bxi/mods/com.bxi.sonic`，并确认控制工程配置会扫描 `/opt/bxi/mods`：

```bash
sudo mkdir -p /opt/bxi/mods
sudo git clone https://github.com/konodoki/com.bxi.sonic.git /opt/bxi/mods/com.bxi.sonic
```

如果目录已经存在，应单独更新该仓库：

```bash
cd /opt/bxi/mods/com.bxi.sonic
git pull --ff-only
```

主工程不会跟踪该目录。运行时会从配置的 `/opt/bxi/mods` 递归发现其中的 Mod；因此 App 更新工程后该 Mod 仍会保留。

### 1. 更新运动控制工程

源码部署的工程，先在停止相应控制程序后，按照仓库 README 更新、编译并加载环境。以下路径仅为源码工作区示例，请替换为实际目录：

```bash
source /opt/ros/humble/setup.bash
source /opt/bxi/bxi_ros2_pkg/setup.bash
cd ~/bxi_ws/bxi_rl_controller_ros2_example
git pull --ff-only
bash build.sh
source ./install/setup.bash
ros2 pkg prefix remote_controller
ros2 pkg prefix bxi_example_py_elf3
```

`build.sh` 用于编译，成功结束后还需要启动控制程序。首次部署或相关源码变更后编译；日常启动不需要重复编译。预编译 / App 部署使用对应的更新流程，不要直接套用源码编译步骤。

!!! note "找不到 install/setup.bash 或 remote_controller"
    `source ./install/setup.bash` 报 `No such file or directory`，表示当前目录下没有可加载的安装环境。先检查实际工程目录；例如源码部署可能位于 `/home/bxi/bxi_ws/bxi_rl_controller_ros2_example`，而不是 `/opt/bxi/bxi_rl_controller_ros2_example`。目录存在不代表已经完成编译或包含预编译安装包。

    确认使用的是包含 `build.sh` 的源码工程后，执行上述编译步骤，并在成功后重新 `source ./install/setup.bash`。预编译 / App 部署则使用对应的安装、修复或更新流程。只有两个 `ros2 pkg prefix` 都返回安装路径后才继续启动；否则 `ros2 launch remote_controller remote_controller_keyboard.launch.py` 会因包未安装或环境未加载而失败。包名为 `remote_controller`，其中是下划线。

!!! tip "更新与运行分开"
    不要在已有控制进程运行时编译和替换其安装目录。存在未提交修改时先处理现场配置，再更新。更新结束后，根据运行目标选择下方的仿真或真机入口；部署阶段不统一重启硬件服务。

### 2. 安装 Sonic 依赖

首次使用 Sonic 时，将 PICO 接入依赖安装到实际运行 Sonic 子进程使用的 Python 环境。以下命令需在选定环境中执行；真机由 root 运行时，使用对应的 root 环境：

```bash
python3 -m pip install -r /opt/bxi/mods/com.bxi.sonic/requirements-pico.txt
```

如果未配置代理，或使用默认 PyPI 源时下载缓慢、超时，可在同一 Python 环境中使用清华大学 PyPI 镜像重试。以下命令将超时时间设为 120 秒，并禁用缓存：

```bash
python3 -m pip install \
  -r /opt/bxi/mods/com.bxi.sonic/requirements-pico.txt \
  -i https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple \
  --no-cache-dir \
  --timeout 120
```

依赖只需安装一次；更新工程后如果 `requirements-pico.txt` 发生变化，应重新执行该命令。

### 3. 安装 PICO 应用

下载 [XRoboToolkit-PICO-1.1.1.apk](https://github.com/XR-Robotics/XRoboToolkit-Unity-Client/releases/download/v1.1.1/XRoboToolkit-PICO-1.1.1.apk)，并将 APK 安装到 PICO 头显。安装完成后，可在 PICO 资源库的 未知来源 中找到 `XRoboToolkit`。

## XRoboToolkit PC Service 的启动方式

本页按 SONIC Mod 1.5.0 的启动实现说明。进入 `com.bxi.sonic/sonic_teleop` 后，Sonic 宿主启动 PICO 管理器，再由管理器启动配套的 `RoboticsServiceProcess`。这套启动方式不需要再手动打开另一份 PC Server；现场旧版部署应先核对 `mod.yaml` 和实际启动日志。

!!! warning "只保留 Sonic 一个 SDK 数据客户端"
    使用本教程对应的配套 Service 时，不要让 PC 上的 RobotLinuxDemo / PXREAClientUnity 预览程序，或调用 `xrobotoolkit_sdk.init()` 的独立 SDK 测试脚本，与 Sonic 管理器同时连接同一个 Service。新 SDK 客户端可能终止原反馈订阅；关闭后来启动的程序后，Sonic 也未必自动恢复。头显上的 XRoboToolkit 是必需的发送端，应保持运行。

    日志查看、`ss`、ROS 话题检查和被动 ZMQ 订阅可以用于排查，不要另开 SDK 客户端来“同时看数据”。


## 真机：进入 Sonic 就绪状态 {#hardware-sonic}

本节仅用于真实 ELF3。使用现场已部署的机器人启动方式（遥控器、App 或硬件 launch），只运行一套对应控制实例，不叠加 PC 仿真 launch。

如果源码部署采用 `ros_elf_launch.service`，更新编译后按该部署流程重启服务；预编译 / App 部署使用 App 的启动和停止入口。不要把真机服务重启命令放进 PC 仿真的必经流程。

### 手动启动硬件与控制策略 {#manual-hardware-launch}

需要手动硬件 launch 时，先按现场流程停止已有控制实例，再使用 root 用户启动。以下命令会启动机器人硬件和全身控制策略；将示例路径替换为本机实际控制工程目录，完成启动后再进行下方的遥控器模式切换：

```bash
sudo -i
source /opt/ros/humble/setup.bash
source /opt/bxi/bxi_ros2_pkg/setup.bash
cd /home/bxi/bxi_ws/bxi_rl_controller_ros2_example
source ./install/setup.bash
ros2 launch bxi_example_py_elf3 example_launch_demo_hw.py
```

`sudo -i` 会进入新的 root shell，需要在该 shell 中重新加载环境；此时 `~` 指向 `/root`，所以示例使用绝对工程路径。保持启动终端运行，不要同时启动另一份硬件 launch 或控制服务。

如果已通过 `bxi_robot_config_tool` 生成 `/opt/bxi/robot_config.yaml`，硬件 launch 会自动读取该文件；文件不存在时使用内置默认值。需要显式指定配置时，可用下面的命令替代上一条 `ros2 launch`，不要同时运行两条：

```bash
ros2 launch bxi_example_py_elf3 example_demo_hw.launch.py \
  robot_config_file:=/opt/bxi/robot_config.yaml \
  enable_head:=auto
```

`enable_head:=auto` 根据配置中的 `modules.head.enabled` 决定是否启用头部。

### 使用遥控器进入 Sonic

1. 正常启动 ELF3，确认机器人已完成自检，并使用遥控器让机器人进入行走模式。此时机器人应保持正常站立姿态。

   ![ELF3 处于正常站立状态](../assets/elf3/developer/sonic/normal_state.jpg)

2. 同时按下遥控器的 `LB + RB + X`，请求进入 Sonic 全身遥操状态。

3. 等待机器人完成状态切换。进入 Sonic 就绪状态后，机器人会切换到下图所示姿态；机器人姿态稳定后，再开始 PICO 校准和动作跟随。

   ![ELF3 进入 Sonic 全身遥操就绪状态](../assets/elf3/developer/sonic/sonic_state.jpg)

4. 机器人进入 Sonic 就绪状态并稳定后，依次按照下文“校准 PICO 体感追踪器”“连接 XRoboToolkit”和“校准姿态并开始跟随”三节完成操作，使用 PICO 对 ELF3 真机进行遥操。

!!! note "没有进入 Sonic 状态"
    请先确认机器人已经处于正常行走模式，再同时按下 `LB + RB + X`。如果仍无响应，请检查运动控制工程是否已更新、重新编译并正确加载。

## PC / MuJoCo 仿真启动 {#pc-mujoco}

适用于已部署好 ROS 2 Humble、控制工程、MuJoCo 运行包和 Sonic Mod 的 Linux PC。以下以 x86_64 PC 和 `/opt/bxi/bxi_rl_controller_ros2_example` 为例；工程目录不同则替换对应 `cd` 路径。

### 1. 终端一：启动仿真与控制器

```bash
source /opt/ros/humble/setup.bash
source /opt/bxi/bxi_ros2_pkg/setup.bash
cd /opt/bxi/bxi_rl_controller_ros2_example
source ./install/setup.bash

SONIC_XRT_SERVICE_DIR=/opt/bxi/mods/com.bxi.sonic/runtime/linux-x86_64/roboticsservice \
ros2 launch bxi_example_py_elf3 example_launch_demo.py \
  2>&1 | tee /tmp/elf3-sonic-sim.log
```

此命令同时启动 MuJoCo 和仿真控制器。不要在第二个终端再执行 `example_launch_demo_hw.py`；那是硬件控制入口。

`SONIC_XRT_SERVICE_DIR` 为本次启动显式选用 Mod 随附的 Service，避免已有系统安装改变运行时选择。该设置不会解除另一份 Service 的端口占用；启动失败时应先核对已有实例。Linux aarch64 主机应使用 `runtime/linux-aarch64/roboticsservice`；不要使用 x86_64 路径。以上命令不会修改系统配置。

保持该终端运行。再次使用相同的 `tee` 命令会覆盖同名日志，需要保留旧记录时先另存。

### 2. 终端二：启动键盘并进入 Sonic

```bash
source /opt/ros/humble/setup.bash
source /opt/bxi/bxi_ros2_pkg/setup.bash
cd /opt/bxi/bxi_rl_controller_ros2_example
source ./install/setup.bash
ros2 launch remote_controller remote_controller_keyboard.launch.py
```

点击键盘控制终端使其获得焦点：

1. 按普通数字 `1`（默认按住至少 0.2 秒），进入基础站立 / 行走状态，并等待稳定。
2. 按 `Shift+2`，即 `@`，请求进入 Sonic。
3. 确认控制状态为 `com.bxi.sonic/sonic_teleop`，再继续后面的 PICO 校准步骤。

默认键盘映射：

| 按键 | 实际功能 |
|---|---|
| `1` | 普通站立 / 行走；也是退出 Sonic 返回基础模式的键盘入口 |
| `Shift+1`（`!`） | PD 刹车，不等同于正常站立 / 行走 |
| `2` | 恢复起身，不是进入行走模式 |
| `Shift+2`（`@`） | 从基础模式进入 Sonic |

MuJoCo 如果显示 `Paused`，点击三维画面后按一次空格恢复运行。空格的作用取决于窗口焦点：这里指 MuJoCo 窗口，不是键盘控制终端。

### 3. 终端三：检查仿真状态与实时数据

保持终端一、终端二运行，另开第三个终端执行以下检查。进入 Sonic 后可检查控制器和管理器状态；完成 PICO 校准并开始跟随后，再核对实时数据日志。

```bash
cd /opt/bxi/bxi_rl_controller_ros2_example
source ./install/setup.bash

timeout --signal=INT 12s ros2 topic echo \
  /simulation/state_machine_info --once --full-length --field data

grep -E 'Body tracking data available|Calibration complete|StreamMode switch|source chunks ready|reference status' \
  /tmp/elf3-sonic-sim.log | tail -30
```

预期 `current.name` 为 `com.bxi.sonic/sonic_teleop`，`pico_manager` 和 `smpl_bridge` 为 `running`。日志中的 `live_reference` 需与当前动作时间对应，不能仅凭历史成功行判定正在跟随。上述日志路径对应本页的仿真启动命令；真机使用其实际控制日志。

### 4. 完成 PICO 校准并验证跟随

按下文“校准 PICO 体感追踪器”“连接 XRoboToolkit”“校准姿态并开始跟随”的顺序操作。仿真中的 ELF3 应已稳定；仅看到图形窗口不代表已进入 Sonic。

## 校准 PICO 体感追踪器

每次开始全身遥操前都建议重新校准体感追踪器，以减少人体姿态和地面高度偏差。

1. 将两个体感追踪器分别固定在左右腿上。追踪器的按钮和指示灯一侧应朝向身体上方，然后按下按钮开启追踪器。

2. 戴好 PICO 头显并拿起左右手柄。在 PICO 主界面点击右下角的 体感追踪器。

   ![在 PICO 主界面打开体感追踪器](../assets/elf3/developer/sonic/pico_screen1.png)

3. 确认两个腿部追踪器均已连接，然后点击 开始校准，按照头显中的引导完成校准动作。

   ![确认追踪器连接并开始校准](../assets/elf3/developer/sonic/pico_screen2.png)

4. 校准完成后，点击 调整地面，按照提示将虚拟地面调整到实际地面位置。

   ![调整 PICO 体感追踪的地面高度](../assets/elf3/developer/sonic/pico_screen3.png)

5. 观察界面中的虚拟人物。操作者活动头部、双手和双腿时，虚拟人物应同步变化，且双脚应基本贴合地面。

   ![确认虚拟人物与操作者动作同步](../assets/elf3/developer/sonic/pico_screen4.png)

## 连接 XRoboToolkit

1. 返回 PICO 资源库，在 未知来源 中打开 `XRoboToolkit`。

   ![在未知来源中打开 XRoboToolkit](../assets/elf3/developer/sonic/pico_screen5.png)

2. 确认头显、左右手柄和两个追踪器均有足够电量。PICO 与运行 Sonic 的主机应位于同一局域网；仿真填写 PC 的局域网 IP，真机填写机器人的局域网 IP。

3. 在 XRoboToolkit 的 Network 区域点击 `PC Service` 右侧的 Enter，输入运行 Sonic 的主机 IP 并连接；如果 PC Service 刚刚重启，点击 `Reconnect` 重新建立连接。

4. 按下表检查追踪和发送选项：

   | 区域 | 选项 | 设置 |
   |---|---|---|
   | Tracking | `Head` | 勾选 |
   | Tracking | `Controller` | 勾选 |
   | PICO Motion Tracker | `Mode` | 选择 `Full-body` |
   | PICO Motion Tracker | `High-Acc` | 勾选 |
   | PICO Motion Tracker | `Num` | 设置为 `2` |
   | Data & Control | `Send` | 勾选 Tracking 页中的发送开关 |
   | Data & Control | `Switch w/ A Button` | 关闭，避免 A 键改变发送状态 |

   上表列出本流程必须核对的项目。`Hand`、`sharedNetwork` 等其他选项按所用客户端版本的说明设置；是否正常跟随仍需完成后面的验收检查。

5. 确认 Network 区域的 `Status` 显示为 `WORKING`，日志中没有持续报错。保持佩戴头显、XRoboToolkit 在前台；摘下头显或切换应用可能暂停发送。`WORKING` 或顶部 FPS 本身不能证明 Sonic 已收到有效身体数据，还需要后面的控制器验收。

   ![配置 XRoboToolkit 全身追踪和数据发送](../assets/elf3/developer/sonic/pico_screen6.png)

## 校准姿态并开始跟随

1. 操作者面向与机器人一致的方向，全身保持直立。双臂自然下垂，肘关节弯曲约 90°，前臂水平向前，使身体和双臂呈下图所示姿态。

   ![Sonic 全身遥操初始校准姿态](../assets/elf3/developer/sonic/inital_pose.png)

2. 首次进入 Sonic、管理器处于 `OFF` 时，保持姿态稳定，同时按住左右 PICO 手柄的 `A + B + X + Y` 约 1 秒，请求校准。仅按一次；在已校准的运行模式里再次按这组键，会切回 `OFF`，不是刷新校准。

3. 全部松开 A、B、X、Y，保持姿态和朝向一致，并等待约 3 秒。确认主机日志出现 `Calibration complete` 和 `OFF -> PLANNER`。如果提示仍在等待身体帧，应检查追踪和发送，不要反复按 ABXY。

4. 同时按住 PICO 手柄的 `A + X` 约 1 秒后松开，确认 `PLANNER -> POSE`，再缓慢移动双臂、小幅转体和屈膝。控制器应出现 `reference status: live_reference`，并在仿真或真机中观察到对应跟随。

5. 需要停止实时跟随时，再按一次 `A + X`，从 `POSE` 切回 `PLANNER`。当前版本消耗已缓冲参考后保持最后的动作参考，不保证自动恢复默认姿态，也不等同于退出 Sonic。恢复实时跟随时，再按一次 `A + X` 切回 `POSE`；不要连续重复按键。

6. 确认已停止实时跟随后，真机使用机器人遥控器的 `RB + X` 退出 Sonic 并返回正常行走模式；PC 仿真在键盘控制终端按普通数字 `1`。

常用按键如下：

| 设备 | 按键 | 功能 |
|---|---|---|
| 机器人遥控器 | `LB + RB + X` | 从行走模式进入 Sonic 就绪状态 |
| PICO 左右手柄 | `A + B + X + Y` | `OFF` 中请求校准；运行模式中再次按下会切回 `OFF` |
| PICO 左右手柄 | `A + X` | 校准后在 `PLANNER` / `POSE` 间切换；退出 POSE 后保持最后的动作参考，不保证回到默认姿态 |
| 机器人遥控器 | `X` | 在未按肩键或扳机键时重置朝向对齐 |
| 机器人遥控器 | `RB + X` | 退出 Sonic 并返回正常行走模式 |
| PC 键盘 | `1` / `Shift+2`（`@`） | 基础站立 / 行走与进入 Sonic；键盘终端需获得焦点 |


## 验收检查

按“设备 → Sonic 就绪 → 校准 → 实时数据 → 机器人跟随”的顺序验收：

1. 两个腿部追踪器均在线且电量充足，PICO 体感界面的头部、双手和双腿随操作者变化。
2. XRoboToolkit 的 `Head`、`Controller`、`Full-body` 和 Tracking `Send` 正确设置，连接状态为 `WORKING`。
3. 控制器已进入 `com.bxi.sonic/sonic_teleop`；仅有键盘输入日志不代表状态切换成功。
4. 主机日志出现校准成功，并按顺序进入 `OFF -> PLANNER -> POSE`。
5. 控制器出现 `PICO source chunks ready` 和 `reference status: live_reference`，操作者小幅动作时，仿真或真机跟随。
6. 再按一次 `A+X` 后停止实时跟随，保持参考；按相应退出键返回基础模式。

## 常见问题

### 安全操作注意事项

- 供电与电量：启动前检查机器人、PICO 头显、手柄及体感追踪器，确认设备已开机，电量均高于 50%。对于支持边充边用的设备，建议在调试期间接入电源，并妥善布置线缆，避免影响活动。
- 真机支撑与安全距离：真机进入 Sonic 状态的过程中，必须使用支架可靠支撑机器人。机器人周围至少 1 米范围内不得有人员进入。
- 重新校准：重新开始遥操前，必须按本文流程重新完成 PICO 姿态校准。确认校准成功并全部松开 A、B、X、Y 后，再按一次 A+X 开始实时跟随。

### XRoboToolkit 无法连接控制主机

- 确认 PICO 与运行 Sonic 的主机位于同一局域网；
- 仿真填写 PC IP，真机填写机器人 IP；不要填写 PICO 自己的 IP；
- 确认当前使用的是哪台有电头显；更换头显后重新连接并校准，不要继续按旧头显 IP 过滤网络数据；
- 检查 IP 地址是否因网络切换发生变化；
- 确认 XRoboToolkit 状态为 `WORKING`，并查看日志中的连接错误。

### 虚拟人物的腿部不跟随或脚底悬空

- 检查两个腿部追踪器是否均已连接且电量充足；
- 确认追踪器的按钮和指示灯一侧朝向身体上方；
- 重新执行 开始校准 和 调整地面；
- 确认 XRoboToolkit 中 `Mode` 为 `Full-body`、`Num` 为 `2`。

### 无法进入 Sonic 就绪状态

- PC 仿真：确认仅运行仿真入口，在键盘终端按 `1` 后再按 `@`，并核对当前控制状态；
- 真机：确认完成自检并处于正常行走模式，再按机器人遥控器的 `LB + RB + X`；
- 确认 Sonic Mod 被加载；源码部署更新后完成编译，预编译 / App 部署按相应更新流程操作；
- 首次使用时，确认 `requirements-pico.txt` 中的依赖安装在实际运行管理器的 Python 环境。

### 完成校准后机器人不跟随

先检查当前管理器模式，再决定按键，不要把反复 ABXY 作为通用修复：

| 当前情况 | 检查和操作 |
|---|---|
| `OFF` | 确认身体追踪和 Send 有效；按一次 ABXY 请求校准，全部松键，等待校准成功 |
| 已校准、`PLANNER` | 全部松键后按一次 `A+X`，确认进入 `POSE` |
| `POSE`，但没有新姿态 | 检查头显是否佩戴、应用前台、Tracking Send、设备电量与网络；检查额外 SDK 客户端 |
| `live_reference` 正常，但 MuJoCo 不动 | 检查 MuJoCo 是否 `Paused`；恢复仿真后再核对关节反馈 |
| 管理器或桥为 `faulted` | 查第一次启动错误和 Service 占用，不要继续让操作者重复校准 |

如果主机持续提示 `No body frames from PICO`，即使头显显示 FPS 大于 0，也不能判定身体帧已到达 Sonic。先核对电量、Full-body、Tracking Send 和前台状态；必要时只重开头显上的 XRoboToolkit，重新连接，并复核重开后的 Controller 和 Full-body 设置。身体数据恢复后，再按当前模式执行校准。不要同时另开 SDK 探针来验证。

### Unity 预览能看到手柄，但 Sonic 不跟随

PC Unity 预览和 Sonic 是不同的 SDK 接收程序。本文对应的配套 Service 收到新 SDK 订阅时会终止已有反馈订阅，且旧客户端可能无法自动恢复；因此预览能动不能证明 Sonic 同时收到了数据。

1. 关闭 unity 预览或测试程序；保持头显上的 XRoboToolkit 运行。
2. 重新建立 Sonic 管理器的 SDK 会话。PC 仿真可结束本页的仿真 launch 后重新启动，再执行重连和校准；如需保留仿真进程，由维护人员只恢复 PICO 管理器及所属 Service。
3. 真机按现场维护流程恢复，确认状态与姿态稳定后再校准。不要在真机运行中照抄仿真重启操作。
4. 用当前按键日志、`POSE` 和 `live_reference` 确认恢复，而不是只看 Service 进程和 TCP 连接。

该机制是一种已确认的故障可能性，不表示所有“不跟随”都由 Unity 导致。头显没电、模式关闭、发送暂停和仿真暂停也应分别核查。

### Service 或管理器启动失败

进入 Sonic 后，确认日志中的 Service 路径和进程父子关系，检查是否已有独立 Service 占用了端口：

```bash
pgrep -af 'manager_launcher.py|RoboticsServiceProcess|RobotLinuxDemo'
ss -lntp '( sport = :5556 or sport = :5557 or sport = :60061 )'
ss -ntp '( sport = :60061 or dport = :60061 )'
```

60061 绑定在 `127.0.0.1` 是这套配套 Service 的正常配置：它供本机 SDK 使用，不是让头显直接连接的端口。同一条回环连接可能显示客户端和服务端各一行，应按客户端 PID 判断数量。

先确认实例由谁启动，再通过其原启动入口结束额外实例；不要使用 `pkill python3`、`killall` 或复制旧 PID 批量停止程序。只有 `manager_state` 状态包或 `ESTABLISHED` 连接，不能证明身体数据在持续更新。

### 机器人动作方向与操作者不一致

先停止实时跟随，让操作者与机器人面向同一方向并重新校准。若仅朝向存在偏差，可在未按下肩键或扳机键时，单独按机器人遥控器的 `X` 重置朝向对齐。

### 跟随过程中出现卡顿或姿态跳变

停止大幅动作，并检查 PICO 与机器人的无线网络质量、追踪器连接状态和 XRoboToolkit 日志。恢复跟随前应重新确认初始姿态和周围安全；问题持续存在时，退出 Sonic 状态后重新校准和连接。

## 参考资料

- [bxi_rl_controller_ros2_example](https://github.com/bxirobotics/bxi_rl_controller_ros2_example)
- [Sonic Mod 仓库](https://github.com/konodoki/com.bxi.sonic)
- [XRoboToolkit Unity Client](https://github.com/XR-Robotics/XRoboToolkit-Unity-Client)
