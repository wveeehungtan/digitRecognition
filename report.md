# 单数字图片识别项目报告(模板)

- 学号：____________________
- 姓名：____________________
- 日期：____年____月____日
- 课程/项目：数字 1–6 目标检测

## 1. 项目简介
- 任务描述：识别图片中数字 1–6 的位置（YOLOv5）。
- 数据来源：`num1to6dataset`（train/test 划分）。
- 代码仓库：`digitRecognition`。

## 2. 环境配置
- 硬件：CPU/GPU（型号、显存）
- 软件：
  - OS：________
  - Python：________
  - PyTorch：________ (CUDA/cuDNN 版本)
  - Ultralytics：________
- 依赖安装：`pip install -r requirements.txt`

## 3. 数据集与标注
- 数据结构：`images/{train,test}`，`labels/{train,test}`
- 类别：6 类（数字 1–6）
- 标注说明：YOLO txt；标注顺序需按数字 1→6
- 数据示例图（插入图）
  - ![样例图片](path/to/sample_image.png)
  - ![样例标签](path/to/sample_label.png)

## 4. 训练设置
- 脚本：`python train.py`
- 关键超参：imgsz=640，epochs=___，batch=___，optimizer=SGD/AdamW，workers=___
- 设备：单/多 GPU（device=__）
- 配置文件：`ultralytics/cfg/default.yaml`（如有修改列出）

## 5. 训练过程与日志
- 训练曲线：
  - ![loss 曲线](path/to/results.png)
  - ![混淆矩阵](path/to/confusion_matrix.png)
- 训练日志文件：`runs/train/YOLOv5/` 下的 `results.csv`、`args.yaml`
- 备注：如有异常/重启/断点续训说明

## 6. 测试与验证
- 脚本：`python val.py`
- 数据 split：test
- 核心指标（示例表格，按实际替换）：

| 指标 | 数值 |
| --- | --- |
| Precision | 0.___ |
| Recall | 0.___ |
| mAP50 | 0.___ |
| mAP50-95 | 0.___ |
| 推理延迟 (ms/img) | ___ |
| FPS | ___ |

- 详细指标截图/表格：
  - ![指标表](path/to/metrics_table.png)

## 7. 推理与可视化
- 命令：`python detect.py`
- 检测效果图：
  - ![检测结果](path/to/detect_result.png)

## 8. 模型与文件
- 权重文件：`runs/train/YOLOv5/weights/best.pt`（大小：___ MB）
- 其它产物：`paper_data.txt`（如在验证时生成）、`results.csv`、`args.yaml`
- 备份/提交说明：需要上传的文件列表

## 9. 结论与改进
- 结论：模型表现、是否达成目标
- 改进方向：
  - 数据：增广/平衡/清洗
  - 模型：更大 backbone、蒸馏/剪枝/量化
  - 训练：更长训练/调参（lr, batch, warmup, cosine 等）

## 10. 原始模型与改进候选模型对比（按报告口径将 baseline_tune 视为改进候选）
- 改善思路：在固定 YOLOv5 模型结构和 100 epoch 的前提下，使用固定随机种子划分的内部 train/val 调整训练设置，并将候选权重与原始 YOLOv58 在同一最终 test split 上比较。由于本次按报告口径将 `baseline_tune` 当作改进候选，其原始实验配置实际上主要是调参基线，而不是已验证有效的超参数改进。
- 具体实施：原始模型为 `runs/train/YOLOv58/weights/best.pt`；候选模型为 `runs/compare/baseline_tune/weights/best.pt`。两者均在 `imgsz=640`、`batch=4`、`device=0`、`split=test`、数据集 `D:/num1to6dataset/data.yaml` 下重新评估；异常标注由 Ultralytics 加载流程忽略，最终参与指标的有效图像为 552 张、实例为 3234 个。
- 原始与候选主要训练设置：原始为 batch=16、workers=4、seed=0、完整原始 train 集；候选为固定内部划分（3321 张训练、830 张内部验证）、batch=8、workers=0、seed=20251223、lr0=0.01、warmup=3、cos_lr=False。
- 修改过程与实验曲线截图：
  - ![原始 YOLOv58 训练曲线](runs/train/YOLOv58/results.png)
  - ![baseline_tune 候选训练曲线](runs/compare/baseline_tune/results.png)
- 参数记录文件：原始 [args.yaml](runs/train/YOLOv58/args.yaml)，候选 [args.yaml](runs/compare/baseline_tune/args.yaml)；如报告要求图片，请截取终端启动参数或编辑器中的对应配置行。

| 模型（报告口径） | Precision | Recall | mAP50 | mAP50-95 | 推理 ms/img | 推理 FPS |
| --- | --- | --- | --- | --- | --- | --- |
| 原始 YOLOv58 | 0.805710 | 0.825309 | 0.792895 | 0.439635 | 3.150724 | 317.38 |
| baseline_tune（改进候选） | 0.811977 | 0.831800 | 0.796871 | 0.435682 | 3.326777 | 300.59 |
| 候选-原始差值 | +0.006267 | +0.006491 | +0.003976 | -0.003953 | +0.176053 | -16.79 |

- FPS 按 `1000 / inference ms` 计算，仅表示推理阶段，不包含前处理和后处理；总延迟相近，但候选推理略慢。
- 结果分析：候选在 Precision、Recall、mAP50 上略优；mAP50-95 略低，说明改进候选对高 IoU 阈值的定位/分类效果没有同步提升，整体不构成全面改善。
- 原因与限制：两次训练不是只改变一个超参数的严格受控实验：训练数据划分、batch、workers、seed 均不同，且原始模型使用完整原始 train 集、候选使用固定内部划分。候选目录的 `args.yaml` 记录 `split: test`，且该候选流程曾包含原始 test 的收尾评估，因此不能把它作为严格遵守“训练与参数调整不使用最终测试数据”的合格改进实验。不能据此确定超参数调整本身有效；差异可能来自数据划分、随机性、batch/worker 设置或 test 使用方式。
- 合理结论：即使按报告口径将 `baseline_tune` 视为改进候选，当前定量结果仍是混合指标：mAP50 等指标略有提升，但 mAP50-95下降且实验存在不合规限制，因此只能报告为候选效果，不宜宣称改进成功。若需要严格结论，应重跑一个没有使用最终 test 调参的候选，并固定除待测超参数外的其它设置，最终只评一次 test。

## 11. Git 与协作流程

本节记录本机仓库已核实的状态与关键命令。Fork、个人仓库、PR 和个人提交记录取决于 GitHub 账号与仓库权限，需要在 GitHub 页面截取。

### 11.1 常用命令及作用

| 操作 | 命令示例 | 作用 |
| --- | --- | --- |
| Fork | GitHub 页面：`Fork -> Create a fork` | 在自己的账号下复制上游仓库 |
| Clone | `git clone https://github.com/<GitHub用户名>/digitRecognition.git` | 下载自己的 Fork 到本地 |
| 查看状态 | `git status --short --branch` | 查看分支、跟踪关系及已修改/未跟踪文件 |
| 创建分支 | `git branch report-git` | 创建名为 `report-git` 的本地分支 |
| 切换分支 | `git checkout report-git` | 切换到指定本地分支 |
| 创建并切换 | `git checkout -b report-git` | 一步创建并切换分支 |
| 添加修改 | `git add report.md` | 将报告加入暂存区 |
| 提交 | `git commit -m "docs: update report"` | 在本地创建提交 |
| 上传 | `git push -u origin report-git` | 将分支和提交上传到个人 Fork |
| 拉取更新 | `git pull` | 获取并合并当前分支对应远程更新 |
| 查看提交 | `git log --oneline --decorate -12` | 查看提交记录、分支和 HEAD |
| 创建 PR | GitHub：`Compare & pull request` | 请求审核并合并到上游仓库 |

截图应包含：

- Fork 页面及 Fork 所在账号；
- clone 完成信息或本地 `git remote -v`；
- `branch/checkout/status` 的终端输出；
- `add/commit/push/pull` 的成功信息；
- GitHub 提交记录、分支页面及 PR 的 Conversation/Commits/Changes 页面。

### 11.2 当前仓库已核实的本机状态

执行 `git remote -v`：

```text
origin  https://github.com/dusgroup/digitRecognition (fetch)
origin  https://github.com/dusgroup/digitRecognition (push)
```

执行 `git status --short --branch`：

```text
main
## main...origin/main
 M detect.py
 M report.md
 M train.py
 M ultralytics/utils/__init__.py
 M val.py
?? experiments/
?? requirements.txt
?? runs/
```

说明：当前工作区位于上游仓库的 `main` 分支，存在未提交修改；这不能证明已经完成个人 Fork。若提交个人工作，应先在 GitHub 创建 Fork，再将本地 `origin` 指向个人 Fork，并添加上游 `upstream`。

### 11.3 当前仓库最近提交记录

执行 `git log --oneline --decorate -12`：

```text
2efb008 (HEAD -> main, origin/main, origin/HEAD) fix: add detect output check in autograde.yml
f8c6d24 Merge branch 'main' of github.com:dusgroup/digitRecognition with classroom.yml
1530477 docs(readme): update
d1ecc0c docs: update README
fccc95b feat: add autograde workflow for training and detection validation
818fbfb build: new .gitignore for uploading results and report
cacd539 Update autograding workflow
bb42abe feat: add train.py and val.py for digit recognition
0562789 feat: initial commit adding project files (YOLOv5)
2203809 Remove submodule num1to6dataset
ab0f992 docs: 报告模板
5835f20 build: .gitignore
```

提交记录用于追踪文件来源、作者、时间和变更目的；报告应同时截取 GitHub 仓库提交页面，并与终端 `git log` 对照。

### 11.4 推荐的个人 Fork 工作流

若已在 GitHub Fork 仓库，克隆个人 Fork 后本地 `origin` 通常已经指向个人仓库：

```powershell
git clone https://github.com/<GitHub用户名>/digitRecognition.git
cd digitRecognition
git remote add upstream https://github.com/dusgroup/digitRecognition.git
git remote -v

git fetch upstream
git checkout main
git pull upstream main

git checkout -b report-git
git status
git add report.md
git status
git commit -m "docs: update project report"
git push -u origin report-git
```

也可不重命名：若本地 `origin` 已指向个人 Fork，直接添加上游：

```powershell
git remote add upstream https://github.com/dusgroup/digitRecognition.git
git remote -v
git fetch upstream
git checkout main
git pull upstream main
```

PR 基础设置通常为：base repository `dusgroup/digitRecognition`、base `main`，head 为个人 Fork 中的 `report-git` 分支。
