# 主仓库更新说明

## 1.9.2

新增基于 [HanTTS](https://github.com/junzew/HanTTS) 的本地 TTS 服务，减少了等待 TTS 合成的耗时，并且支持用户自己录制语音！

详见：[HanTTS 安装](https://wukong.hahack.com/#/install?id=hantts-安装（可选）) 。

## 1.9.1

wukong.py 新增 upload 命令，支持独立进程上传 QA 集 ，以避免重建 AnyQ 的 solr 索引时卡住主线程。

详见：[QA 集配置（非 GUI 方式）](https://wukong.hahack.com/#/anyq?id=qa-%e9%9b%86%e9%85%8d%e7%bd%ae%ef%bc%88%e9%9d%9e-gui-%e6%96%b9%e5%bc%8f%ef%bc%89)

## 1.9.0

在 1.9.0 中，wukong-robot 引入了 [AnyQ](https://github.com/baidu/AnyQ) 作为一种全新的本地聊天机器人的方案。不仅加快了对话的响应速度，用户还可以非常方便地在后台管理端定制和完善更多的问答，并贡献他们的QA集，一起使得 wukong-robot 更加智能！

详见：

- [在 wukong-robot 中使用 AnyQ](https://wukong.hahack.com/#/anyq)。

## 1.8.3

移除了 Conversation 类的 `play` 方法废弃的 `volume` 参数。

音乐插件要实现调节音量，可以继承 [MusicPlayer](https://github.com/wzpan/wukong-robot/blob/master/robot/Player.py#L114) ，里头提供了直接修改系统音量的方法。

## 1.8.2

SoxPlayer 支持播放网络音频，以支持 [WangYiYun](https://wukong.hahack.com/#/contrib?id=wangyiyun) 等插件直接调用并播放远程音乐。

## 1.8.1

### 主要变更

去掉 Player 模块中 Python 3.7 以上才能使用的 `subprocess.run` 的 `encoding` 参数，改为兼容 3.5 的 `universal_newlines` 参数。

## 1.8.0

### 主要变更

1. `Player` 模块下封装了一个通用的 [MusicPlayer](https://github.com/wzpan/wukong-robot/blob/master/robot/Player.py#L114) 类，提供了暂停、播放、上一首、下一首及音量控制的基本能力。
2. `say()` 方法新增了 `wait` 参数，可以用于将异步语音提示改为同步语音提示，避免与后面添加的音频混到一起。
3. 修改了音量调节的实现，改成了直接修改系统音量。这带来的好处是可以免重新播放，直接修改播放中的音乐的音量。

### 详细说明

#### 1. 新的 `MusicPlayer` 类

`Player` 模块下封装了一个通用的 [MusicPlayer](https://github.com/wzpan/wukong-robot/blob/master/robot/Player.py#L114) 类，提供了暂停、播放、上一首、下一首及音量控制的基本能力。

当你想自己写播放器时，你只需要准备好音乐播放列表，然后就可以调用这个类的构造函数，然后跟其他插件一样实现几个基本方法即可。

一个可供参考的范例是 [LocalPlayer](https://github.com/wzpan/wukong-robot/blob/master/plugins/LocalPlayer.py) 。

#### 2. `say()` 方法的 `wait` 参数

为了实现打断 wukong-robot 说话，无论是 `say()` 方法还是 `play()` 方法，都是在一个子线程里执行最终的播放的。新手往往会因此遇到一个问题：如果我们连续调两句 `say()` 方法，我们就会发现第二句会打断前面一句的话，导致第一句话没说全。

``` py
# 写法1：错误的用法❌
# 第二句会打断第一句
self.say('你好')
self.say('世界')
```

在以前，如果你希望做到第一句说完才讲第二句，你可能需要用到 `onCompleted` 回调：

``` py
# 写法2：使用异步回调✅
# 第一句讲完后，自动触发讲第二句的匿名函数
self.say('你好', onCompleted=lambda: self.say('世界'))
```

但是现在你可以写成这样：

``` py
# 写法3：阻塞主进程✅
# 第一句会阻塞主线程直到讲完
# 所以不会被第二句打断
self.say('你好', wait=True)
self.say('世界')
```

要注意的是第二种写法是异步的，不会阻塞线程。因此在播放过程中，可以实现随时打断；而第三种写法则会阻塞主线程，因此在第一句话播放过程中无法实现打断。当第一个句子较长的时候，长时间无法打断依然会影响体验，这时候应该考虑写成第二种写法。

## 1.7.0

### 主要变更

将科大讯飞的ASR改为新的流式接口。

### 注意事项

主仓库有新增依赖，更新后请在主仓库目录执行 `pip3 install -r requirements.txt` 安装下依赖。

## 1.6.9

### 主要变更

1. 支持LRU缓存自清理；
2. chat接口支持返回音频URL。

### 详细说明

#### 1. LRU 缓存自清理

从 1.6.9 开始，wukong-robot 支持了缓存 LRU 自清理。自动淘汰删除久未使用的缓存，可以将缓存目录控制在一定的体积以内，避免造成过多的空间浪费。你可以在配置文件中配置缓存的淘汰策略：

``` yaml
# 是否定期清理temp目录下的缓存音频
lru_cache:
    enable: true # true: 开启; false: 关闭
    days: 7 # 清理超过多少天没有使用的文件
```

#### 2. chat 接口支持返回音频 URL

`/chat` 接口新增了 `audio` 返回值，支持返回音频的 URL ：

| 参数名 |  说明  |
| ---   | ----- |
| code  | 返回码。0：成功；1：失败 |
| message | 结果说明 |
| audio | TTS 音频的 url 地址（注意：不缓存的音频将在一分钟后被自动清理）    |

注意：对于不缓存的音频（`cache` 值为 `False` 的情况下），一分钟后该音频将会被自动清理，而不再可用。