# Qwen3.5-4B 两轮视觉 LoRA 与 Jetson 方案

[查看两轮资料与比较报告](https://github.com/dong20368-creator/qwen3.5-4b-vision-lora-round2/releases/tag/round2-7500)

## 项目概览

本项目围绕 Qwen3.5-4B 的视觉任务开展两阶段 LoRA 训练与评估，并记录面向 Jetson 的部署方案。部署组合使用一个 joined 基座、一个 YOLO 检测器和两个不同训练阶段的 LoRA；适配器不是完整基座，也没有直接相加两个 LoRA 权重。

### 快速了解

- **训练关系**：首轮 run-003 后继续二轮 7500 步；不是直接相加两套 LoRA 权重。
- **部署组合**：一个 joined 基座与视觉投影、一个 YOLO26s 检测器和两套 LoRA；按问题切换适配器。
- **资料范围**：发行版提供两轮训练资料与对照报告；完整基座和引用原图未上传。
- **验证状态**：本机 CPU 已做轻量初检；尚未连接 Jetson，也未验证板端构建、内存、速度和完整 UI。

## 资料与下载

资料入口：在 Releases 的 round2-7500 发行版下载并解压所需文件：qwen3.5-4b-vision-lora-main.zip（首轮适配器、配置与使用说明）、round2-results-transfer.zip（二轮 adapter、训练清单、脚本、日志与评估）、checkpoint-7500-transfer.zip（独立断点），以及同基座对照包和报告。完整基座和引用原图未上传。

## 首轮训练

首轮训练：run-003 使用 30,821 张训练图像、149,137 条样本，训练 37,285 步。LoRA 作用于语言模型的部分注意力和前馈投影层，rank 8、alpha 16、dropout 0.05。首轮资料包含提示格式、加载示例和评估。首轮原始 fastbase 与二轮 joined 基座不能假定完全相同；同基座的两轮对照见发行版报告。

## 第二轮训练与评估

### 训练与数据混合

第二轮从首轮 run-003 LoRA 继续，使用 joined 基座、双 A100，总 batch 8、学习率 5e-5，完成 7,500 步。专项数据共 60,000 条：38,284 条原 absent/count、20,990 条其他原训练样本，以及 363 个教师预测与原标注不一致的候选各重放两次（726 条），共 59,274 个唯一键，排除 1 条可能冲突。候选由训练图上的 YOLO26m 预测辅助筛选，再由首轮模型预测辅助选择难例。原标注保留，教师预测只用于采样，不作为新标签；YOLO 未检出不等于目标不存在。训练与验证图片路径交集为零。这是样本混合与重放，不是直接融合两个 LoRA 权重。

### 产物与断点

成果包包含最终 adapter、配置/processor、训练清单、构建与训练脚本、日志和真实验证结果；构建脚本及数据清单位于 round2 目录。它不含引用的图像、完整基座权重或软件环境，脚本依赖原始路径。adapter 不是独立模型，需配合同一 joined 基座及 processor；九个基座文件的 SHA-256 在 round2/base-sha256.txt。独立 checkpoint 包还含优化器、随机状态和元数据，但未做端到端恢复测试。

### 评估范围

成果、断点与首轮同基座对照包见 Releases。真实验证集共 3,013 条、621 张图；第二轮有 4 条触及 128 token 上限，短答案严格匹配可能低估语义等价结果。首轮对照使用同一 joined 基座，不等于首轮原 fastbase 配置。此验证不代表 Jetson 上的速度、内存或完整端到端表现。
## Jetson 组合与部署

### 模型组合与切换

组合方式：一个与二轮 joined 基座对应的 Qwen3.5-4B Q4_K_M 模型 joined-q4_k_m.gguf，配同源视觉投影 joined-vision-f16.gguf；一个 YOLO26s 检测器；首轮 step37285-f32.gguf 和二轮 step7500-f32.gguf 两套 LoRA。llama-server 常驻加载基座、视觉投影和两套 LoRA；按问题切换适配器：位置类走首轮，数量等问题走二轮，其余默认二轮。YOLO 提供候选框，检测与问答串行错峰，不是两个基座或把两套 LoRA 同时相加。图像最小 1024 tokens，上下文 4096。

### 部署步骤与交付目录

部署步骤针对本机已有的 dual-prep-v2-release 应用交付目录，不是网页发行包，也不是 JetPack 烧录镜像。把整个交付目录复制到已配置的 Jetson Linux，在该目录依次运行 bash board.sh verify、bash board.sh check、bash board.sh build、bash board.sh smoke、bash board.sh preview；任何一步失败先停下检查。build 构建检测引擎与 llama-server，smoke 检查检测和双 LoRA，preview 仅监听 127.0.0.1:18080。详细操作及依赖以交付目录 README.txt 为准。

### 环境与文件要求

设备要求 Jetson Orin、CUDA、TensorRT 10，Python 环境含 cv2、numpy、torch、tensorrt，另需 cmake、g++、make、nvcc、trtexec 和 flock。LIVE 依赖 ~/vision-lab/kimi_cloud 并监听 0.0.0.0:8080，设备上已有服务时须先核实切换方式。GitHub 中没有上传完整基座、Jetson 运行包或转换后的 GGUF；上述文件来自本机交付目录。

### 验证状态与限制

验证状态：本机 CPU 已加载两套 LoRA，并分别用位置和数量问题得到非空输出；交付清单校验与脚本语法检查通过。这只是轻量初检，不代表准确率或完整端到端效果。尚未连接 Jetson，也未验证板端构建、内存、速度和完整 UI；A100 预验证已取消。
