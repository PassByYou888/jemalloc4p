# jemalloc4p：Pascal 版 jemalloc

> **Z 系开源项目导航**：本项目属于 Z 系开源生态。项目入口 [zpascal.net/](https://zpascal.net/) · 能力与下载总览 [zpascal.net](https://zpascal.net/) · 桌面工作台 [Z-Studio](https://zpascal.net/zstudio.html) · 开源主页 [GitHub @PassByYou888](https://github.com/PassByYou888) · 问题反馈 [Issues](https://github.com/PassByYou888/jemalloc4p/issues)

> 中文版：[README.md](README.md) | English version: [README_en.md](README_en.md)

> **开发理念：以人类为中心，借助 AI 的力量。** 老张的所有项目都坚持这一原则：离开 AI 之后，人类仍然可以胜任并接手现有的开发。例如，你现在使用一个仓库的代码继续开发，可以完全脱离 AI，依靠源码、文档和常规工程流程独立完成；AI 只是加速开发的力量，不是接手项目的门槛。

适用于 Delphi 与 FPC 的 jemalloc 兼容实现（支持 Windows、Linux 与 ROS）。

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

## 授权与法律风险自评清单

> 本清单为工程自评，不构成法律意见，也不构成权利无瑕疵担保；使用或分发前请阅读根 `LICENSE`、`THIRD_PARTY_NOTICES.md` 与 `LICENSES/`。

- **根许可**：MIT（见根目录 `LICENSE`）；第三方组件（如有）保留其原许可。
- **源码再分发**：保留根 `LICENSE`、版权声明、源文件头归属与第三方许可提示；修改第三方文件须保留原声明并注明修改。
- **二进制与模型分发**：随包附带本仓库的许可与第三方声明；若 Release 附件包含第三方库/模型，按上游要求附带其许可全文与归属。
- **商业/闭源分发**：可保留版权与许可声明后使用原创部分；如包含 GPL/LGPL/专有第三方文件，须先逐项核对其义务并替换或取得授权。
- **专利与标准**：如涉及编解码、算法、模型或行业标准，仓库许可不授予专利许可，商业分发前自行做 FTO/专利评估。
- **无担保**：软件按“现状”提供，不附带适销性、特定用途适用性或不侵权担保，使用风险自担。
- **结论**：如不能接受上述任一残余风险，请先替换相关组件、取得授权或停止使用/分发。

## 关于作者

**老张（QQ: 600585）** — 独立开发者（PassByYou888），长期维护 Z 系开源项目。项目与反馈：<https://github.com/PassByYou888>。
