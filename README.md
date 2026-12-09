# 深度学习四次实验（2026 秋）

内蒙古大学电子信息工程学院《深度学习》课程四次实验的完整代码与正式运行结果。

- 姓名：高浩天
- 学号：0241121840
- 专业：通信工程（产教融合培养）
- 年级：2024 级

## 目录结构

```
code/
  lab1.py       实验一：PyTorch 基础与梯度下降比较
  lab2.py       实验二：多元线性回归与逻辑回归
  lab3.py       实验三：全连接网络与卷积网络分类
  lab4.py       实验四：RNN 与 LSTM 字符级文本生成
  lab_utils.py  四次实验共用工具（未修改）
  corpus.txt    实验四字符级语料
results/        各组正式运行的图表、CSV 与 JSON（不含模型权重）
```

## 环境

- Python 3.12
- torch 2.15.0、torchvision 0.29.2、numpy 2.5.4、matplotlib 3.11.2、scikit-learn 1.9.1
- 默认 CPU 运行

安装依赖：

```bash
python -m pip install -r requirements.txt
```

## 运行

在 `code` 目录下执行（正式实验去掉 `--smoke`，每次使用新的 `--out` 目录）：

```bash
python lab1.py --lr 0.01 --out ../results/l1_lr001
python lab1.py --lr 0.1  --out ../results/l1_lr01
python lab1.py --lr 0.5  --out ../results/l1_lr05

python lab2.py --task regression --out ../results/l2_reg_base
python lab2.py --task regression --lr 0.1 --out ../results/l2_reg_lr
python lab2.py --task regression --batch-size 128 --out ../results/l2_reg_batch
python lab2.py --task binary --out ../results/l2_bin_base
python lab2.py --task binary --lr 0.1 --out ../results/l2_bin_lr
python lab2.py --task binary --batch-size 128 --out ../results/l2_bin_batch

python lab3.py --dataset iris --epochs 100 --out ../results/l3_iris16
python lab3.py --dataset iris --epochs 100 --hidden 32 --out ../results/l3_iris32
python lab3.py --dataset mnist --data-root ../data --out ../results/l3_mnist
python lab3.py --dataset cifar10 --data-root ../data --out ../results/l3_cifar

python lab4.py --model rnn --epochs 40 --out ../results/l4_rnn24
python lab4.py --model lstm --epochs 40 --out ../results/l4_lstm24
python lab4.py --model lstm --seq-len 48 --epochs 40 --out ../results/l4_lstm48
```

MNIST/CIFAR-10 首次运行需联网下载，数据目录 `data/` 未随仓库提交。

## 主要结果

| 实验 | 配置 | 关键指标 |
|---|---|---|
| 实验一 | lr=0.01 / 0.1 / 0.5 | 最终 MSE 0.8603 / 0.009582 / 0.009579，手动与自动求导一致 |
| 实验二 | 回归基线 / lr=0.1 / bs=128 | 测试 MSE 0.0376 / 0.0383 / 0.0668 |
| 实验二 | 分类基线 / lr=0.1 / bs=128 | 测试准确率 91.0% / 92.5% / 84.5% |
| 实验三 | Iris h=16 / h=32 | 测试准确率均为 90.0% |
| 实验三 | MNIST / CIFAR-10 | 测试准确率 94.98% / 48.01% |
| 实验四 | RNN T=24 / LSTM T=24 / LSTM T=48 | 困惑度 1.2576 / 1.2642 / 1.2536 |

每个结果目录包含 `config.json`、`history.csv`、`metrics.json` 及对应图表；分类任务另有 `predictions.csv` 与混淆矩阵，实验四另有 `generated.txt`。

## 说明

- 仓库不包含数据集、虚拟环境、缓存和模型权重 `best.pt`。
- 报告 PDF 单独提交，不在本仓库中。
