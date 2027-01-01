# Genie Sim 仿真环境安装与配置指南

> 一份基于真实实践的 Genie Sim Benchmark **v2.0** 安装、配置与排错指南。

## 重要版本说明

本教程记录的是 **Genie Sim Benchmark v2.0 + Isaac Sim 4.5.0** 的历史安装流程，不适用于官方仓库当前的默认分支。

- **新安装**：从 [Genie Sim 官方仓库](https://github.com/AgibotTech/genie_sim) 开始。官方当前默认使用 Isaac Sim 6.2，安装与镜像选择见 [官方 Docker 指南](https://github.com/AgibotTech/genie_sim/blob/main/docker/README.md)。
- **复现旧环境**：使用与你原有 v2.0 环境一致的代码快照和场景资产。官方已停止支持 Isaac Sim 4.5；不要把新版代码或镜像与本文的旧命令混用。

## 目录
- [系统要求](#系统要求)
- [第一步：安装NVIDIA驱动](#第一步安装nvidia驱动)
- [第二步：安装与配置Docker](#第二步安装与配置docker)
- [第三步：获取代码与场景资产](#第三步获取代码与场景资产)
- [第四步：构建Docker镜像](#第四步构建docker镜像)
- [第五步：启动仿真容器](#第五步启动仿真容器)
- [第六步：运行仿真任务](#第六步运行仿真任务)
- [扩展使用](#扩展使用)
- [常见问题 (FAQ)](#常见问题-faq)
- [许可证与致谢](#许可证与致谢)

## 系统要求
<a id="系统要求"></a>

| 组件 | 最低要求 | 推荐配置 |
| :--- | :--- | :--- |
| **操作系统** | Ubuntu 22.04 LTS | Ubuntu 22.04 LTS |
| **CPU** | Intel Core i7 (第7代) / AMD Ryzen 5 或更高 | Intel Core i7 (第12代) 或更高 |
| **内存** | 32 GB | 64 GB |
| **GPU** | NVIDIA GeForce RTX 3070 (8GB显存) | NVIDIA GeForce RTX 4090D 或更高 |
| **GPU驱动** | 版本 535.129.03+ | 版本 550.120+ |
| **存储** | 50 GB 可用空间的 SSD | 1 TB NVMe SSD |

## 第一步：安装NVIDIA驱动
<a id="第一步安装nvidia驱动"></a>

1.  **检查当前驱动状态**：
    ```bash
    nvidia-smi
    ```
    如果此命令能正确输出显卡信息表格，可跳至下一步。若报错 `NVIDIA-SMI has failed...`，则需继续安装。

2.  **通过系统仓库安装驱动**（以550版本为例）：
    ```bash
    sudo apt update
    sudo apt install nvidia-driver-550
    ```
    **安装完成后必须重启计算机。**

3.  **处理安全启动 (Secure Boot)**：
    - 重启时，如果系统启用了UEFI安全启动，可能会进入**紫色或蓝色的“MOK管理”界面**。
    - **务必在此界面完成密钥注册**：选择 “Enroll MOK” -> “Continue” -> “Yes”，然后输入你在安装过程中设置的密码。
    - **若键盘在界面无响应**，请换用**有线USB键盘**或**笔记本电脑自带键盘**操作。
    - 这是驱动能否成功加载的关键步骤。

4.  **最终验证**：
    ```bash
    nvidia-smi
    ```
    确认命令输出中包含正确的驱动版本和GPU状态。

## 第二步：安装与配置Docker
<a id="第二步安装与配置docker"></a>

1.  **安装 Docker（两种方式选一种）**：
    - 使用 Ubuntu 自带的软件源：
      ```bash
      sudo apt update
      sudo apt install docker.io
      ```
    - 如果要使用 Docker 官方发行的 Docker Engine，按 [Docker 官方 Ubuntu 安装指南](https://docs.docker.com/engine/install/ubuntu/#install-using-the-apt-repository) 配置其 apt 软件源。已有 `docker.io` 时，先按官方指南检查并处理冲突包，不要在上面的命令之后再运行一键安装脚本。
    - 如果本机已安装 Docker，先做下方的 `hello-world` 验证；正常运行就不用重装。

2.  **将当前用户加入 `docker` 组**，避免每次使用 `sudo`：
    ```bash
    sudo groupadd -f docker
    sudo usermod -aG docker $USER
    newgrp docker # 刷新当前会话的组权限，或注销后重新登录
    ```
    **权限提示**：`docker` 组拥有相当于 root 的权限。仅在可信的个人开发机上按需加入；也可保持使用 `sudo docker`。（参见 [Docker 官方说明](https://docs.docker.com/engine/install/linux-postinstall/)）

3.  **验证安装**：
    ```bash
    docker run hello-world
    ```
    看到欢迎信息即表示安装成功。

### 安装 NVIDIA Container Toolkit（推荐）

为了确保 Docker 容器能够直接使用宿主机的 NVIDIA GPU，需要安装 NVIDIA Container Toolkit。

1.  **配置仓库并安装工具包**（参考 [NVIDIA 官方安装指南](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)）：
    ```bash
    # 添加仓库密钥和源
    curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
      && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
      sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
      sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

    sudo apt-get update
    sudo apt-get install -y nvidia-container-toolkit
    ```

2.  **配置 Docker 使用 NVIDIA 运行时并重启**：
    ```bash
    sudo nvidia-ctk runtime configure --runtime=docker
    sudo systemctl restart docker
    ```

3.  **验证安装**：
    运行一个测试容器，检查 `nvidia-smi` 能否在容器内正常工作：
    ```bash
    docker run --rm --gpus all nvidia/cuda:12.1.0-base-ubuntu22.04 nvidia-smi
    ```
    如果该命令成功输出与宿主机相似的 GPU 信息，则表明容器 GPU 支持已配置正确。

## 第三步：获取代码与场景资产
<a id="第三步获取代码与场景资产"></a>

1.  **进入旧版 Genie Sim 代码目录**：在本地打开与 v2.0 环境匹配的代码快照。直接克隆官方默认分支会得到新版代码，不能用于接下来的构建命令。

2.  **下载场景资产 (Assets)**：
    - 访问 [GenieSimAssets on HuggingFace](https://huggingface.co/datasets/agibot-world/GenieSimAssets)。
    - 根据页面指引下载完整资产包。
    - **解压到本地目录，例如 `~/assets`**。确保解压后目录结构为 `~/assets/objects/`, `~/assets/scenes/` 等。

## 第四步：构建Docker镜像
<a id="第四步构建docker镜像"></a>

1.  在项目根目录执行构建命令。**此过程耗时较长（约0.5-2小时），需保持网络稳定**。
    ```bash
    docker build -f ./scripts/dockerfile -t registry.agibot.com/genie-sim/open_source:latest .
    ```

2.  **构建问题排查**：

    **网络超时**：先看构建日志，确认失败的是 `git clone` 还是 `pip install`，再分别检查构建环境能否访问 Git 仓库或 Python 包索引。不要为通用超时增大 [`http.postBuffer`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-httppostBuffer)：它只影响 Git 的 HTTP POST 请求，并不能修复 Python 包索引的连接问题。

    **彻底重建**：若缓存导致问题，使用 `docker build --no-cache ...`。

## 第五步：启动仿真容器
<a id="第五步启动仿真容器"></a>

1.  **使用脚本启动容器**（确保在 `~/genie_sim` 目录）：
    ```bash
    SIM_ASSETS=~/assets ./scripts/start_gui.sh
    ```
    **成功标志**：
    *   终端输出 `access control disabled...` 和一长串**容器ID**。
    *   **NVIDIA Isaac Sim 的图形化仿真窗口会自动弹出**。

2.  **解决容器命名冲突错误**：
    如果提示容器名称 `/genie_sim_benchmark` 已被占用，先确认旧容器的状态和数据存放位置：
    ```bash
    docker ps -a --filter name=genie_sim_benchmark
    docker inspect --format '{{json .Mounts}}' genie_sim_benchmark
    ```
    如果旧容器仍在运行且包含需要保留的工作，请先保存任务输出并正常退出仿真程序；不要直接强制删除。容器自身可写层中的文件会随容器删除而丢失，即使挂载目录中的文件还在（参见 [Docker 存储说明](https://docs.docker.com/engine/storage/)）。

    **仅在确认旧容器不再需要、重要数据已备份后**，若它仍在运行先停止，再删除已停止的容器并重新启动：
    ```bash
    docker stop genie_sim_benchmark # 仅在容器仍运行时执行
    docker rm genie_sim_benchmark # 仅在停止后容器仍存在时执行
    SIM_ASSETS=~/assets ./scripts/start_gui.sh
    ```
    避免直接使用 `docker rm -f`，它会强制终止正在运行的容器（[Docker rm 官方说明](https://docs.docker.com/reference/cli/docker/container/rm/)）。
    **重要**：请保持运行此命令的终端窗口开启，它维持着容器运行。

## 第六步：运行仿真任务
<a id="第六步运行仿真任务"></a>

Genie Sim 采用 **客户端-服务器架构**，需要两个终端协作。

### 1. 启动 gRPC 服务器
*   **打开一个新终端**，进入项目目录：
    ```bash
    cd ~/genie_sim
    ```
*   进入正在运行的容器内部：
    ```bash
    ./scripts/into.sh
    ```
    提示符变为 `root@[容器ID]:~/workspace/main#` 表示成功。
*   在容器内启动服务器：
    ```bash
    run_server --enable_curobo True
    ```
    成功启动后，终端将开始持续滚动日志。

### 2. 运行基准测试任务
*   **再打开一个新终端**（在宿主机，无需进入容器）：
    ```bash
    cd ~/genie_sim
    ./scripts/autorun.sh genie_task_supermarket_stock_shelf
    ```
*   如果一切顺利，客户端将连接到服务器，仿真任务将在 Isaac Sim 图形窗口中开始运行。

**至此，你已成功运行第一个仿真任务！**

## 扩展使用
<a id="扩展使用"></a>

掌握基础运行后，可通过 `./scripts/autorun.sh` 探索更多功能模式：

| 模式 | 命令示例 | 说明 |
| :--- | :--- | :--- |
| **基准测试** | `./scripts/autorun.sh genie_task_cafe_espresso` | 运行其他评测任务。 |
| **键盘遥控** | `./scripts/autorun.sh genie_task_cafe_espresso keyboard` | 用键盘实时控制机器人（需先启动 `run_server`）。 |
| **运行模型** | `./scripts/autorun.sh iros_open_drawer infer UniVLA` | 运行基线AI模型（需先准备模型文件）。 |
| **清理** | `./scripts/autorun.sh clean` | 清理临时文件与进程。 |

## 常见问题 (FAQ)
<a id="常见问题-faq"></a>

<details>
<summary><b>Q1: 运行 `nvidia-smi` 始终失败，提示“Driver not loaded”？</b></summary>

这不一定是 Secure Boot 密钥未注册。先根据报错和当前内核状态定位原因，不要直接关闭安全启动：

```bash
mokutil --sb-state
lsmod | grep -E '^(nvidia|nouveau)'
sudo dmesg | grep -Ei 'NVRM|nvidia|nouveau|module verification|key was rejected'
```

*   **Secure Boot 已启用且内核日志明确提示模块签名或密钥被拒绝**：按照第一步完成待注册的 MOK，或使用与当前内核匹配的已签名驱动模块。参见 [Ubuntu Secure Boot 说明](https://documentation.ubuntu.com/security/security-features/platform-protections/secure-boot/)。
*   **`Failed to initialize NVML: Driver/library version mismatch`**：驱动更新后可能仍加载旧内核模块；先正常重启，再验证 `nvidia-smi`。
*   **`No devices were found` 且 `nouveau` 已加载**：按 [Ubuntu NVIDIA 驱动排错指南](https://ubuntu.com/server/docs/how-to/graphics/install-nvidia-drivers/#troubleshooting) 检查开源驱动冲突，而不是把所有错误归因于 Secure Boot。

先确定故障原因，再调整对应配置；驱动版本仍须与本文所复现的旧版仿真环境兼容。

</details>

<details>
<summary><b>Q2: 任务运行时提示“Failed to connect to gRPC server[0]”？</b></summary>

这表示客户端未能连接到 gRPC 服务，但不一定是服务没有启动，也可能是服务仍在初始化、启动后退出或连接地址不匹配。按以下顺序排查：

1. 在宿主机运行 `docker ps -a --filter name=genie_sim_benchmark`，确认容器存在且处于运行状态。容器已经退出时，查看 `docker logs --tail 100 genie_sim_benchmark` 了解退出前的容器日志。
2. 查看执行 `run_server --enable_curobo True` 的独立终端，确认命令没有因异常退出，并等待服务初始化完成。通过 `./scripts/into.sh` 启动的交互进程日志应优先查看该终端；`docker logs` 不一定包含它的输出。
3. 若容器和服务均正常但客户端仍连接失败，核对旧版 `autorun.sh` 使用的连接地址、端口与服务端实际监听配置是否一致，再运行单个基准任务验证连接。不要仅凭报错反复重建镜像或删除容器。

参考：[Docker 容器状态](https://docs.docker.com/reference/cli/docker/container/ls/)、[Docker 日志](https://docs.docker.com/engine/logging/)、[gRPC 状态码](https://grpc.io/docs/guides/status-codes/)。

</details>

<details>
<summary><b>Q3: 报错找不到 `object_parameters.json` 等资产文件？</b></summary>

*   **检查资产路径**：确认 `SIM_ASSETS` 环境变量指向的路径（如 `~/assets`）完全正确。
*   **检查解压结果**：确认资产包已**完整解压**，目录结构应为 `~/assets/objects/benchmark/...`。

</details>

<details>
<summary><b>Q4: Isaac Sim 窗口卡顿或无响应正常吗？</b></summary>

**首次启动或加载新场景时**，由于需要编译着色器和加载资源，界面出现几分钟的卡顿是**正常现象**。请观察运行 `run_server` 的终端，只要日志在持续滚动，程序就在正常工作。

</details>

<details>
<summary><b>Q5: Docker容器启动失败，如何排查？</b></summary>

*   使用 `docker ps -a` 查看容器状态。
*   使用 `docker logs <容器ID>` 查看具体错误日志。
*   确保宿主机的显卡驱动和Docker配置（尤其是NVIDIA Container Toolkit）正确。

</details>

## 许可证与致谢
<a id="许可证与致谢"></a>

*   **本教程** (`genie-sim-setup-guide`) 采用 [MIT License](LICENSE) 授权。
*   本教程所描述和引用的核心仿真框架 **[Genie Sim Benchmark](https://github.com/AgibotTech/genie_sim)**，其源代码与数据遵循其自身的开源许可证：
    *   `source/geniesim` 与 `source/data_collection` 目录下的内容基于 **Mozilla Public License 2.0 (MPL-2.0)**。
    *   `source/scene_reconstruction` 等项目包含多重许可证，具体细节请参阅其项目内的 LICENSE 文件。
*   本教程为基于 Genie Sim v2.0 的实践记录，与官方无隶属关系。新版安装与支持范围以 [官方仓库](https://github.com/AgibotTech/genie_sim) 为准。
