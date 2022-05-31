# 软件使用说明

> Date：2022-3-25    Author：董钢    link：https://github.com/Pilab-XMU/XMe_DataAnalysis

## basic module

### 下载

地址：https://github.com/Pilab-XMU/XMe_DataAnalysis/releases

![image-20220415092934295](软件使用说明.assets/image-20220415092934295.png)

在github上下载最新版本exe文件，并放置在本地目录下（最好是英文路径）

### start

双击打开可执行程序

![image-20220415093127475](软件使用说明.assets/image-20220415093127475.png)

### 修改仪器拟合参数

![image-20220415093238984](软件使用说明.assets/image-20220415093238984.png)

在里面修改拟合参数

![image-20220415093400252](软件使用说明.assets/image-20220415093400252.png)



修改完成，在下图地方选择对应的设备！

![image-20220415093458503](软件使用说明.assets/image-20220415093458503.png)

### 修改处理参数

![image-20220415094111514](软件使用说明.assets/image-20220415094111514.png)

### 加载数据

点击open按钮，加载多组tdms数据文件。

![image-20220415094147879](软件使用说明.assets/image-20220415094147879.png)

### 运行

点击run，运行

![image-20220415094305798](软件使用说明.assets/image-20220415094305798.png)

### 调整绘图参数

直接运行得到的结果图如下，可能需要调整

![image-20220415094342856](软件使用说明.assets/image-20220415094342856.png)

绘图区参数说明：

![image-20220415094517532](软件使用说明.assets/image-20220415094517532.png)

**参数说明：**

bins：对应坐标轴方向的疏密程度，bins越大越稀疏，具体可百度“hist bins”或“直方统计 bins”进行原理学习

xleft，xright：x轴范围

yleft，yright：y轴范围

vmax：colorbar上限

**注意：**

修改绘图参数后，无需重新运行，直接点redraw即可！

![image-20220415094838036](软件使用说明.assets/image-20220415094838036.png)

### 数据存储

先设置存储路径：

![image-20220415095049734](软件使用说明.assets/image-20220415095049734.png)

再点下图的按钮进行数据存储，点击之后会让你输入文件夹名字，方便区分！（不可重复！！）

![image-20220415095114656](软件使用说明.assets/image-20220415095114656.png)

保存结果示例：

![image-20220420222738850](软件使用说明.assets/image-20220420222738850.png)

## psd module

### 下载

下载同basic module的方式，在同一个网址，选择对应的模块下载即可！

### 说明

psd程序处理的数据的悬停的实验数据，所以需要首先经过basic module进行处理，并将结果保存在进行psd处理。

### start

双击打开可执行程序

![image-20220420221447748](软件使用说明.assets/image-20220420221447748.png)

###　参数修改

需要修改的参数即图中红框中的参数。

![image-20220420222053127](软件使用说明.assets/image-20220420222053127.png)

logGHigh：电导上限

logGLow：电导下限

Frequence：采样频率

windowsize：（可默认）窗口大小，会影响结果，应当比basic module中的additional length小1000-2000最佳

### 数据加载

点击open进行数据加载：

![image-20220420222958633](软件使用说明.assets/image-20220420222958633.png)

加载的数据是经过basic module处理并保存的singletrace.npz文件：

![image-20220420223041187](软件使用说明.assets/image-20220420223041187.png)

![image-20220420223054343](软件使用说明.assets/image-20220420223054343.png)

### 运行

点击run

![image-20220420223117131](软件使用说明.assets/image-20220420223117131.png)

### 调整绘图参数

![image-20220420223156081](软件使用说明.assets/image-20220420223156081.png)

original和staticPSD分别为左右图的图像设置，参数意义一致，以original为例说明：

xlimit：x轴左右范围（建议先跑一遍，再根据结果调整）

ylimit：同上

vmin，vmax：图像colorbar范围，vmin建议不要动，适当调整vmax

mapunder，mapover：建议默认不要动

colormap：配色文件

bins：同basic module中bins含义

fitlow，fithigh：椭圆拟合的圆半径比例范围：如果结果不对，按需调整

### 数据存储

点击save，数据会存储在basic module分析后存储目录下，并自动新建一个文件夹：StaticPSDAnalysis

![image-20220420224100631](软件使用说明.assets/image-20220420224100631.png)

## iv module

### 下载

下载同basic module的方式，在同一个网址，选择对应的模块下载即可！

### start

双击打开可执行程序

![image-20220528194230163](软件使用说明.assets/image-20220528194230163.png)

### 参数说明

需要调整的参数见图中红框

![image-20220528194647957](软件使用说明.assets/image-20220528194647957.png)

scanRange：扫描范围，一般是1不用改

peakStart：电导上限

peakEnd：电导下限

### 加载数据

点击open加载数据：

![image-20220528194847107](软件使用说明.assets/image-20220528194847107.png)

### 运行

点击run运行

![image-20220528194907381](软件使用说明.assets/image-20220528194907381.png)

### 调整绘图参数

![image-20220528194919968](软件使用说明.assets/image-20220528194919968.png)

绘图参数说明：

bins：同前文提到的bins意义

imax，imin：电流上下限（图像中）

gmax，gmin：电导上下限（图像中）

vmax，vmin：图像colorbar范围

### 数据存储

先设置存储路径：

![image-20220528200759386](软件使用说明.assets/image-20220528200759386.png)

再点下图的按钮进行数据存储，点击之后会让你输入文件夹名字，方便区分！（不可重复！！）

![image-20220528200825666](软件使用说明.assets/image-20220528200825666.png)