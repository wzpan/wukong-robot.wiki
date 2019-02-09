# 安装 wukong-robot

## 1. 克隆本仓库：

``` bash
git clone https://github.com/wzpan/wukong-robot.git
```

## 2. 安装 sox 和 PyAudio：

### Linux 系统：

``` bash
sudo apt-get install python-pyaudio python3-pyaudio sox
pip install pyaudio
```

### Mac 系统：

``` bash
brew install portaudio sox
pip install pyaudio
```

> 如果你没有 Homebrew ，参考[本文](http://brew.sh/)安装

## 3. 安装依赖的库：

``` bash
cd wukong-robot
pip install -r requirements.txt
```

## 4. 编译 _snowboydetect.so

[手动编译 snowboy](https://github.com/wzpan/snowboy) ，得到 _snowboydetect.so ，以支持更多的平台。

``` bash
git clone https://github.com/wzpan/snowboy.git  # 使用我fork出来的版本以确保接口兼容
cd swig/Python3
make
cp _snowboydetect.so 悟空的根目录/snowboy/
```

如果 make 阶段遇到问题，尝试在 [snowboy 项目 issue 中找到解决方案](https://github.com/Kitt-AI/snowboy/issues) 。

使用 Mac 、Ubuntu 和 Deepin 系统的用户也可以试试预编译好的版本：

* [Mac](http://hahack-1253537070.file.myqcloud.com/misc/snowboy-mac/_snowboydetect.so)
* [Ubuntu](http://hahack-1253537070.file.myqcloud.com/misc/snowboy-ubuntu16.04/_snowboydetect.so)
* [Deepin](http://hahack-1253537070.file.myqcloud.com/misc/snowboy-deepin/_snowboydetect.so)
