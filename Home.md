## How to use 
在下载该脚本，配置好环境后。需要根据个人情况在config.py中设置配置文件，包括数据路径、输出文件夹路径、模型路径、权重路径以及百度地图密钥
### ems-dx:
该脚本可以用于对急救数据进行分类，根据急救对象的性别、年龄、主诉、现病史、初步诊断、补充诊断与呼救原因，将其分为25种急救原因与疾病。

1）打开终端或cmd，从电脑命令行进入到项目所在路径，可通过以下命令实现：
>`cd ems120`\
> `python scripts/ems-dx.py`

2）终端会显示输入文件路径，与输出文件夹路径。完成分类后，数据可在输出路径中找到。\
![p1.png](https://github.com/GaoXieQing/ems120/blob/main/images/p1.png?raw=true)

注意：若使用自己的训练集进行训练，需要注意数据集格式的修改，如文本中自变量的选取，与因变量的标注

### ems-map
该脚本可以通过急救数据的现场地址，对急救数据进行地理编码，其中调用了百度地图地理编码API， 需要在[百度地图开放平台](https://lbsyun.baidu.com)申请密钥。

1）打开终端或cmd，从电脑命令行进入项目所在路径，可通过以下命令实现：
>`cd ems120`\
> `python scripts/ems-map.py`

2）终端会显示输入文件路径，以及你的百度API密钥。完成地理编码后，数据可在输出路径中找到。\
![p2.png](https://github.com/GaoXieQing/ems120/blob/main/images/p2.png?raw=true)

注意：百度地图API一个密钥地理编码上限为5000个/天，数据量过大时需要多个密钥，也可以[在此](https://lbsyun.baidu.com/cashier/quota)购买升级服务。



## How to use in HPC
如何在HPC中使用ems-dx.py与train_model.py

1）ssh到HPC，并将数据与脚本等文件进行上传

2）环境配置\
首先需要加载HPC中的anaconda软件，然后进行pytorch环境配置，如下：
> `module load python/anaconda3/5.2.0`\
> `conda create -n ems120 python=3.11`\
> `conda activate ems120`\
> `pip install -r requirements.txt`

配置好环境后，在修改对应.sh文件中的环境路径与文件路径后，利用一下代码进行任务提交：
> `bsub -q gpu -n 20 -J train_model -o train_model.LOG -e train_model.ERR < train_model.sh`\
> `bsub -q gpu -n 20 -J ems-dx -o ems-dx.LOG -e ems-dx.ERR < ems-dx.sh`
