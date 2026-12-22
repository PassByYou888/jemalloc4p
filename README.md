# jemalloc for pascal

> **开发理念：以人类为中心，借助 AI 的力量。** 老张的所有项目都坚持这一原则：离开 AI 之后，人类仍然可以胜任并接手现有的开发。例如，你现在使用一个仓库的代码继续开发，可以完全脱离 AI，依靠源码、文档和常规工程流程独立完成；AI 只是加速开发的力量，不是接手项目的门槛。
jemalloc for delphi/fpc compatible(win/linux/ros)

---

## 系统支持

- ARM Linux
- MIPS Linux
- IA32 Linux
- X64 Linux
- win32
- win64
- server2012
- server2016
- server2019
- ROS

---

## 编译器和IDE平台支持

- delphiXE10以上的版本
- fpc
- codetyphon

---

## 制作jemalloc4p的导火索

- **fpc-jemalloc** 这是已知的一个fpc开源库,它对delphi支持不友好,并且不提供windows动态库,**开源jemalloc库但不支持delphi,可以当成针对delphi的做法,不是开源**
- **fastmm5** 原生MM库,个人一直很喜欢,但是对于fpc和多平台支持不好
- 我的开源项目 **ZServer4D/ZAI/zAnaylsis** 这些库如果放到FPC,MM是个大问题
- **jemalloc** 目前是FPC程序可挂载MM库的最佳选择

---

## 构建检查

- 建议编译前把 https://github.com/jemalloc/jemalloc 拉下来对比jemalloc.h的函数原型
- 原型如果发生变化,可能jemalloc做了革命性更新,这时可以提个issus,或则自己根据原型重构一下jemalloc4p.pas

### windows 预编译下列了动态库

- 32位系统使用 **jemalloc_IA32.dll**
- 64位系统使用 **jemalloc_X64.dll** 
- windows已在引入代码自动区分系统,把jemalloc4p.pas包含进工程后自动生效
- **提示：windows预编译库需要vcruntime依赖库(vs2022)**


### Linux 编译后才能用

- linux编译会根据系统自动生成,树莓派4p大概2分钟左右完成
- 编译后把**libjemalloc.so**考到工程目录
  - 用nm命令查看一下导出符号,**nm ./libjemalloc.so**,不同环境会影响构建出来的导出符号
  - 在工程引入jemalloc4p.pas后编译,如果发现undefined refence xxx这类东西,需要修改一下导出符号
+ **ZServer4D**如果用fpc在linux跑,上了jemalloc4p,不会再出现收发速度慢的问题
- 使用**ZServer4D**开发IOT板子,jemalloc4p是必备库,不多解释
- ubuntu这类linux如果是裸系统需要提前部署一些东西，sudo apt-get install autoconf automake libtool
- debian系统可以直接编译安装

```batch
git clone https://github.com/jemalloc/jemalloc
cd jemalloc
./autoconf
./configure
make -j4
sudo make install PREFIX=/usr/lib
```

### OSX and IOS 编译后才能用

- 如果使用IOS静态链接库,需要自己编译,弄完以后把libjemalloc.a考到delphi工程来链接
- 如果使用OSX动态库,把libjemalloc.dylib考到delphi工程中一起打包

```batch
$ git clone https://github.com/jemalloc/jemalloc
$ cd jemalloc
$ ./autoconf
$ ./configure
$ make -j2
$ make install
```

# 更新说明

**2024-12** 全部动态库统一使用VS2022构建,依赖库同步更新

---

by.qq600585

2021-6

---

## 项目依赖关系

- 本仓库为独立项目，未声明对其他同系列仓库的强制依赖；构建与运行所需的工具链、第三方组件与模型等条件见上文对应章节。

---

## 技术体系构成

按项目源码文件归类：

- 基础库体系（S01）

---

## 代码量统计

- 代码行（非空、非注释）：572 行
- 物理行：861 行
- 代码文件：6 个
- 语言构成：C/C++ 302 行（52.8%）；Pascal 270 行（47.2%）
- 统计口径：代码行为非空且非注释行，不统计二进制、窗体与工程描述文件。

---

## AI 重生成成本假设估算

> 说明：本仓库代码不一定是全部由 AI 生成，很多可能由人工编写；以下仅为“如果本项目全部代码由 AI 从零重新生成”的假设性估算，不代表实际发生费用。价格按 2026 年 12 月 API 标价（1 美元 ≈ 7.1 元人民币）；假设白天工作（不使用 DeepSeek 夜间空闲折扣），按统计学估算，平均每个项目会失败 3 次以上；这里按 3 次失败保守计算（1 次成功 + 3 次失败重试，共 4 次尝试），每轮尝试按源码 token 的输入 5 倍、输出 2 倍计算，不含缓存与 Batch 折扣。
>
> 所有项目都不是凭空造出来的，而是在反反复复的失败、跌倒与重试中不断尝试做出来的，这也是 AI 智能体开发项目的常态。在智能体与 AI 时代普及之前，作者经常推翻自己的设计与架构；每一次推翻都是一次进步，每一次推翻也都是从头再来。大家可以从 ZServer4D，以及从 ZNet 到 ZNetV2 等项目的演进中看到这种蛛丝马迹。

- 源码规模：约 7,392 tokens（按 3.34 字符/token 抽样换算）
- 假设 token 消耗：输入约 147,840 tokens、输出约 59,136 tokens
- DeepSeek（deepseek-v4-pro 白天价）：约 ¥2.93（$0.41）
- Claude（Claude Sonnet 5.5/5.6）：约 ¥6.30（$0.89）
- GPT（GPT-6.2 Sol）：约 ¥6.30（$0.89）

---

## 关于作者

**老张（QQ: 600585）** — 独立开发者（PassByYou888），长期维护 Z 系开源项目。项目与反馈：<https://github.com/PassByYou888>。
