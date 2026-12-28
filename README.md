CS229  |  Python 编程练习

先完整解压压缩包。练习和参考答案分别存放，请保留原目录。

打开方式（Windows）
1. 在解压后的 CS229 文件夹空白处右击，选择“在终端中打开”，输入 jupyter lab 并回车。
   若系统找不到该命令，可在 Anaconda Prompt 中先用 cd /d "解压后 CS229 文件夹的完整路径" 进入目录，再输入 jupyter lab。
2. 在 JupyterLab 左侧打开 00_学习路线.ipynb。
3. 选 Python 3 (ipykernel) 内核，运行环境检查。打开 01_梯度下降与房价预测.ipynb。
4. 初次可以运行全部单元格。先写 TODO A，再写 TODO B。按 Shift + Enter 运行当前格。
   修改后重跑对应自测和结果格。建议按 Ctrl + S 保存自己的练习记录。

电脑有多个 Python 时，优先使用安装了 NumPy 和 scikit-learn 的 Anaconda 环境。
也可用 VS Code 的 Jupyter 扩展打开 .ipynb 文件，选择同一环境的 Python 内核。
如需在新环境中安装依赖，在该环境的终端运行以下命令（只需首次安装时联网）。
python -m pip install jupyterlab ipykernel numpy scipy "matplotlib>=3.6" scikit-learn threadpoolctl
python -m jupyterlab

讲义使用你已有的 CS229_CN.pdf。全部实验内置数据或本地生成数据，可单独运行。
每个练习有两层折叠提示。只有在想核对完整解法时，才打开“参考答案”中的同名文件。
参考答案已经保留一次实际运行的数字和图，换电脑或库版本后细节可能略有不同。
