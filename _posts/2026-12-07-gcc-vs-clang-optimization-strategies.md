---
layout:       post
title:        GCC 与 Clang 优化策略差异实测
subtitle:     向量化、内联取舍与 LTO 的对照实验
header-img:   img/meson-version/mesoning-bg.webp
date:         2026-12-07
author:       wszqkzqk
catalog:      true
tags:         编译器 GCC Clang Vala C++ LTO SIMD
---

## 实验背景与设计

在 Linux 上维护软件包时，常会遇到一个问题：同一个项目用 GCC 编译和用 Clang 编译，产物有哪些区别？网上常见的对比大多基于专门的基准测试套件，或者直接把“生成了 SIMD 指令”视为优化效果的依据。为了弄清两家编译器在笔者日常维护的代码上如何取舍，笔者在同一台机器上做了一组控制变量实验。

测试环境为 Arch Linux，CPU 是 AMD Ryzen 7 5800H（Zen 3，支持 AVX2 与 FMA），编译器版本分别为 GCC 16.2.1 和 Clang 23.1.5。参与对比的项目覆盖三种典型的代码形态：

- **[Live Photo Converter](https://github.com/wszqkzqk/live-photo-conv)**：笔者用 Vala 编写的实况照片转换工具，核心逻辑在 `liblivephototools.so` 中，包含 GStreamer 视频帧逐像素累加（长曝光合成）和图像导出等操作。
- **[FunValaGtkExamples](https://github.com/wszqkzqk/FunValaGtkExamples)**：一组独立的 Vala/GTK 单文件示例，包括计算全年日出日落的 `sunrisesunset.vala`、按分钟计算全天月球位置级数的 `lunarcalc.vala`，以及 2048 小游戏 `2048gtk.vala`。
- **[PvZ-Portable](https://github.com/wszqkzqk/PvZ-Portable)**：包含 236 个 `.cpp` 文件的 C++20 游戏移植项目，由 SexyAppFramework 引擎与大量手写游戏逻辑组成，内置图像缩放合成与软件三角形光栅化代码。

所有对比均固定为 `Release` 配置（`-O3`），并在此基础上追加 `-march=native` 和 LTO（链接时优化）观察变化。对比指标包括编译期警告、机器码体积、关键函数反汇编、自动向量化日志以及实际运行耗时。

## 控制变量：排除 Vala 前端差异

前两个项目使用 Vala 编写，其编译过程分为两步：`valac` 先将 `.vala` 源码翻译成 C，再调用系统 C 编译器生成机器码。如果两家编译器读到的 C 代码不同，后续的对比就没有意义。

对 `live-photo-conv` 分别用 GCC 和 Clang 配置 Meson 构建后，笔者校验了两边生成的全部 19 个中间 `.c` 文件，SHA256 逐字节相同；`compile_commands.json` 中除了编译器路径外，`-O3 -Wall -fPIC -pthread` 等参数也完全一致，底层链接器同为 GNU `ld.bfd`。对于单文件示例，则先统一用 `valac -C` 生成 C 文件，再分别交给两个编译器处理。因此，后文观察到的差异全部来自 C/C++ 编译器自身的优化与代码生成。

## 编译期表现：警告风格与代码体积

### 警告的覆盖面与侧重点

`live-photo-conv` 在 `-Wall` 下，GCC 输出了 204 条警告，Clang 输出了 169 条。两边共有的警告占了绝大多数，例如 Vala 生成的临时变量赋值后未使用（各 113 条 `-Wunused-but-set-variable`），以及 `%lld` 格式化 `gint64`（LP64 平台上为 `long`）产生的 14 条 `-Wformat`。多出来的部分体现了两家诊断规则的差异：

- **GCC 独有的检查**：34 条 `-Wdiscarded-qualifiers`，其中大部分来自系统头文件 `glib/gatomic.h` 中 `__atomic_load` 的 `volatile` 限定符；另有 13 条 `-Wincompatible-pointer-types`，来自 Vala 将 `char**` 传给 GLib 的 `g_subprocess_newv(const gchar * const *)`。Clang 不认 `-Wdiscarded-qualifiers` 这个选项，并且对中间层带有 `const` 的二级指针转换做了类型安全上的放宽，不再告警。
- **Clang 独有的检查**：将变量使用情况拆分得更细，例如报告了 4 条 `-Wunused-but-set-global`，指向 Vala 为每个类生成但未在文件内读取的静态 `*_parent_class` 指针。

GCC 16 默认标准已是 gnu23，而 Clang 23 默认仍为 gnu17，笔者曾怀疑默认标准版本导致了这些多出告警，但显式切换 `-std=gnu17` 与 `-std=gnu23` 重新检查后，两边的警告数量均未改变，因此这只是编译器自身诊断策略的区别。

到了 `PvZ-Portable`，由于 CMake 默认不传 `-Wall`，常规构建下两边都是 0 警告；抽取 `Board.cpp`、`MemoryImage.cpp`、`GLInterface.cpp` 和 `SWTri.cpp` 显式加上 `-Wall -Wextra` 检查，GCC 与 Clang 依然都是 0 警告。

### 代码体积对比

| 项目 / 产物（`-O3`） | 警告数（GCC / Clang） | `.text` 大小（GCC） | `.text` 大小（Clang） | 差异 |
|---|---|---|---|---|
| `live-photo-conv` 核心库 | 204 / 169 | 88,934 B | 80,145 B | Clang 小 9.9% |
| `sunrisesunset.vala` | 48 / 43 | 26,554 B | 24,732 B | Clang 小 6.9% |
| `2048gtk.vala` | 80 / 68 | 9,050 B | 12,279 B | GCC 小 26.3% |
| `lunarcalc.vala` | 8 / 3 | 24,986 B | 24,071 B | Clang 小 3.7% |
| `PvZ-Portable` 主程序 | 0 / 0 | 3,451,700 B | 2,666,390 B | Clang 小 22.8% |

在由大量小型 Vala 回调组成的单文件示例中，哪家体积更小取决于具体的内联取舍；而在代码量达到数兆字节的 C++ 项目上，未开启 LTO 时 GCC 生成的机器码明显更大，后文会结合 LTO 分析具体原因。与此同时，在所有项目中，两者导出的公开符号表和动态库依赖（`NEEDED`）都保持一致，不存在 ABI 层面的差别。

## 自动向量化在不同代码结构下的表现

考察编译器优化策略，一个直接的方式是观察它如何处理热点循环。三个项目的计算循环分别呈现了三种不同的结果。

### Vala 像素累加循环：Clang 完成向量化，GCC 保持标量

在 `live-photo-conv` 的长曝光合成功能中，核心循环将每帧的 `uint8` 像素逐字节累加到 `uint32` 数组中。反汇编结果显示，GCC 生成的是一个仅 6 条指令的标量循环（`movzx` 读取字节后执行 `add`），即便加上 `-march=native` 也依然保持标量；而 Clang 在默认 `-O3` 下就插入了运行时别名检查，生成了每次处理 4 个像素的 SSE2 循环，加上 `-march=native` 后进一步生成了 4 路展开的 AVX2 主循环（`vpmovzxbd ymm` 扩展像素后执行 `vpaddd ymm`），每次迭代可累加 32 个像素。

一开始笔者以为这是 GCC 的向量化成本模型过于保守造成的，便尝试追加 `-fvect-cost-model=dynamic`，结果 GCC 依旧没有向量化。查阅 GCC 参数默认值才发现，`-O3` 下默认原本就是 `dynamic`（`-O2` 默认才是 `very-cheap`）。开启 `-fopt-info-vec-all` 后，可以看到 GCC 未执行向量化的直接原因：

```text
livephotogst.c:1492:13: missed: couldn't vectorize loop
livephotogst.c:1492:13: missed: not vectorized: unsupported control flow in loop.
```

回看 `valac` 生成的 C 代码，一个简单的 `for (int x = 0; x < row_bytes; x++)` 被翻译成了如下的状态机结构：

```c
gboolean first = TRUE;
while (TRUE) {
    if (!first) {
        x = x + 1;
    }
    first = FALSE;
    if (!(x < row_bytes)) {
        break;
    }
    dst_row[x] += (guint32) src_row[x];
}
```

Clang 的循环规范化 pass（如 LoopRotate）会在向量化之前将这类结构改写为标准的底部测试计数循环（`do-while` 形式），使后续的循环向量化能够触发；GCC 的循环向量化器对入口控制流形态的要求更严格，遇到这种自增与退出判断分离的结构便直接跳过。作为验证，笔者将同样的逻辑单独写成标准的 C `for` 循环交给 GCC 编译，无需任何额外参数，GCC 同样生成了向量代码。

### 手写 C++ 图像缩放循环：GCC 的向量化与展开更充分

如果据此认为 Clang 的向量化能力普遍更强，就会与 `PvZ-Portable` 的数据不符。在用手写 C++ 实现的图像合成与缩放模块 `MemoryImage.cpp` 中，两家编译器都向量化了像素处理循环，从生成的指令看，GCC 的向量化与展开程度更高：

| `MemoryImage.cpp.o` 指标 | GCC `-O3` | Clang `-O3` | GCC `-O3 -march=native` | Clang `-O3 -march=native` |
|---|---|---|---|---|
| 整数打包 SIMD 运算数 | 319 | 131 | 472（AVX2） | 217（AVX2） |

在双线性缩放调色函数 `MemoryImage::SlowStretchBlt` 上，这一差异尤为明显：GCC 将其编译为 5,778 条指令（其中含 134 条整数 SIMD 指令），Clang 为 1,471 条（含 16 条整数 SIMD 指令）。该函数的循环结构规整，GCC 不仅进行了向量化，还对循环和条件分支做了更充分的展开，指令数约为 Clang 的 4 倍，以此减少循环控制与分支判断的开销。

### 天文级数计算循环：均未实现循环向量化，GCC 额外合并了 `sincos` 调用

在 `sunrisesunset.vala` 和 `lunarcalc.vala` 中，情况又完全不同。以计算量更大的 `lunarcalc.vala` 为例，它要遍历一天的 1,440 分钟，每分钟求和一串月球运动周期项，包含二十余次 `Math.sin`、`Math.cos` 以及 `atan2`、`asin` 等调用。

检查两边的向量化日志，输出的都是 `SLP vectorized`（Clang）或 `basic block part vectorized`（GCC）。这意味着编译器只是把同一基本块里相邻的两三个独立浮点加乘打包成了 SIMD 指令，**并没有把遍历 1,440 分钟的主循环向量化**；即便放开浮点约束加上 `-ffast-math -march=native`，两边也依然没有调用向量数学库。原因在于，标准模式下的三角函数是带严格精度和异常语义的标量 `libm` 调用，加上每轮迭代需要写入四个数组并涉及复杂的分支，跨迭代并行的代价过高。

不过在标量数学函数调用上，GCC 多做了一项优化：代码中同一个辐角往往需要同时计算正弦和余弦（例如月球黄经级数使用 `sin`，地月距离级数使用 `cos`），**GCC 在默认 `-O3` 下就自动将配对的调用合并为 `sincos` 一次求出两个值**。在 `lunarcalc` 的单日计算循环中，GCC 的数学库调用总数为 36 次，而默认 `-O3` 的 Clang 调用了 52 次；只有开启 `-ffast-math` 后，Clang 才合并了这部分 `sincos` 调用，将调用数降至 32 次。

## `-march=native` 与实际运行耗时：有 AVX2 不等于更快

在上述三个案例中，`-march=native` 让两个编译器用上了本机支持的指令集：在浮点密集的 `lunarcalc` 中，大量 `a + b * c` 形式的多项式被收缩为 FMA 指令，`update_plot_data` 函数的指令数减少了 13% 到 17%；在 `live-photo-conv` 中，Clang 进一步使用了 256 位宽的 AVX2 像素累加指令。

但落实到可感知的运行时间上，差距却非常小。笔者使用一张内嵌 1080×1440 HEVC 视频（共 51 帧）的实况照片，测试 `live-photo-conv` 使用 GStreamer 后端单独导出长曝光与逐帧图片的耗时（预热 2 轮后，四组交替运行 11 轮取中位数）：

| 构建配置 | 长曝光导出中位数 | 逐帧导出（51 张 JPEG）中位数 |
|---|---|---|
| GCC `-O3` | 640.2 ms | 595.0 ms |
| Clang `-O3` | 634.4 ms | 587.3 ms |
| GCC `-O3 -march=native` | 638.7 ms | 587.6 ms |
| Clang `-O3 -march=native` | 627.4 ms | 588.2 ms |

四组输出的长曝光图片 SHA256 完全一致（`1ed82370b127f904…`），耗时差距仅在 0.2% 到 2% 之间，几乎落在运行波动的范围内（例如 Clang native 组的 20%–80% 分位区间为 625.0–636.6 ms）。原因是这段流程存在两个与编译器指令选择无关的瓶颈：

1. **像素累加受限于内存带宽**：1080×1440 的 RGB 帧约 4.7 MB，但 `uint32` 累加器每帧约 18.7 MB，每帧都要将整个累加器读出再写回，51 帧累计产生约 1.2 GB 的内存读写流量。在 DDR4 内存带宽下，这部分传输本身就需要二十多毫秒，换成 AVX2 只能省下算术单元的周期，省不掉字节搬运的时间。
2. **主要耗时位于系统共享库**：整条命令消耗的约 600 ms 中，绝大部分花在 GStreamer 调用 `libavcodec` 解码 HEVC 以及 gdk-pixbuf 编码 JPEG 上。这些库是系统预编译的动态库，给应用自身加 `-march=native` 并不会重新编译它们。同理，在天文计算示例中，一天 1,440 个点总共只有几万次标量数学调用，耗时不到一毫秒，相比 GTK 窗口初始化和 Cairo 绘图的上百毫秒占比很小。

## C++ 大型项目中的内联策略与 LTO 效果

回到体量最大的 `PvZ-Portable`（236 个 `.cpp`，每次构建使用 16 个线程并行编译，不同配置之间先后串行执行以避免互相干扰）。在未开启 LTO 时，Clang 比 GCC 编译快约 21%（30.3 s 对 38.5 s），且 `.text` 小 22.8%。检查符号表可以看出两家在内联策略上的区别：GCC 在此过程中生成了 1,100 余个按调用点特化的 `.isra`、`.constprop`、`.part` 函数副本，而 Clang 几乎没有生成此类完整克隆，代码形态相对紧凑。

开启 LTO 后，编译器能够跨 `.cpp` 边界进行可达性分析与内联，结果发生了明显变化：

| 构建配置 | 编译+链接总耗时 | 其中链接耗时（峰值内存） | 二进制体积 | `.text` 大小 | 内部函数数 |
|---|---|---|---|---|---|
| GCC `-O3` | 38.5 s | — | 4.45 MB | 3,451,700 B | 4,925 |
| Clang `-O3` | 30.3 s | — | 3.66 MB | 2,666,390 B | 3,913 |
| **GCC `-O3 -flto=auto`** | **27.2 s** | 11.5 s（128 MB） | 3.48 MB | **2,725,184 B** | 3,010 |
| **Clang `-O3 -flto=thin` + lld** | 33.6 s | **9.2 s**（351 MB） | 3.63 MB | 2,785,427 B | 3,024 |
| **Clang `-O3 -flto` + lld（Full LTO）** | 52.6 s | 26.4 s（337 MB） | **3.42 MB** | **2,717,603 B** | **2,174** |

这组数据反映了以下三点：

- **GCC 的 LTO 消除了跨文件重复代码**：没有 LTO 时，GCC 在每个 `.cpp` 内重复展开和特化了大量头文件函数；开启全局可达性分析后，未使用的深层模板与工具函数被丢弃，相同函数被合并，`.text` 较自身无 LTO 基线缩减约 21%。由于前端只需生成中间表示，后端优化集中在裁减后的代码上并行完成，GCC 开 LTO 后的总构建时间反而比不开更快，链接阶段峰值内存为 128 MB。代价是日常修改单个文件后的增量构建需要重新执行 LTO 链接优化，耗时更长。
- **ThinLTO 与 Full LTO 的设计目标不同**：ThinLTO 保留模块边界，依靠跨模块摘要并行导入热点函数，链接最快且支持增量缓存，但不做全程序符号内部化，体积相比 Clang 无 LTO 反而略增；Full LTO 将整个程序合并为单一模块，将非导出符号转为模块内部可见（internalize），并执行跨模块的相同函数合并，内部函数数比基线减少 44%，体积最小，但链接耗时接近 ThinLTO 的三倍。
- **小型动态链接应用受益有限**：作为对照，`live-photo-conv` 开启 LTO 后核心库 `.text` 仅变化约 1%，长曝光耗时依然在 660 ms 左右。LTO 只能优化参与当前链接的代码，已经预编译为系统动态库的 GStreamer、gdk-pixbuf 和 GLib 不参与这一过程。至于跨平台 LTO 体积增减背后的目标文件粒度保留、静态库参与度和符号表因素，笔者在[此前的文章](https://wszqkzqk.github.io/2026/11/18/lto-binary-size-analysis/)中已有专门分析。

## 链接器对构建速度的影响：`bfd`、`lld` 与 `mold`

除了编译器本身，链接器也是构建链路中的重要一环。笔者在同一台机器上补充对比了 GNU `ld.bfd`、LLVM `ld.lld` 和 `mold 3.0.0`：每组测试使用同一批事先编译好的目标文件，仅更换链接器执行最终链接，并通过包装脚本核验实际调用的链接器二进制与产物的节区布局。

在 `live-photo-conv` 这种规模较小的项目上，三者的链接耗时都在几十毫秒（`bfd` 44.9 ms，`lld` 33.0 ms，`mold` 52.3 ms），生成的 `.text` 均为 80,145 B。差异主要体现在 ELF 节区组织方式和动态符号哈希表上：`bfd` 与 `lld` 将只读常量合并进 `.rodata`，`mold` 则按合并属性保留 `.rodata.str1.1` 等独立节区（总节区数从 30 多个增加到 48 个）；对于动态符号哈希表 `.gnu.hash`，`bfd` 在库中生成 1,760 B，`lld` 和 `mold` 分别为 972 B 和 904 B。

在 `PvZ-Portable` 上，笔者分别测试了日常开发常用的带调试信息构建（`RelWithDebInfo`，`-O2 -g`，含约 38.5 MB DWARF 调试信息），以及开启 LTO 后的纯链接阶段耗时与内存占用：

| 构建场景（纯链接阶段） | `ld.bfd` | `ld.lld` | `mold` |
|---|---|---|---|
| `RelWithDebInfo`（无 LTO） | 317.5 ms（RSS 56 MB） | **79.0 ms**（RSS 194 MB） | **131.9 ms（RSS 10 MB）** |
| GCC `-O3 -flto=auto` | 11,919 ms | 未测 | 11,937 ms |
| Clang `-O3 -flto=thin` | — | 9,274 ms（RSS 344 MB） | 9,297 ms（RSS 56 MB） |

注：Clang 的 ThinLTO 常规搭配 `lld` 或 `mold`；GCC 与 `lld` 的 LTO 组合需要编译器驱动显式传入 `-fuse-ld=lld` 以传递匹配的插件参数，本次未纳入比较。

从这张表可以看出，更换链接器的收益集中在不带 LTO 的增量构建上：

1. **日常编译调试（无 LTO）**：面对约 40 MB 的调试信息，`lld` 比 `bfd` 快约 4 倍，`mold` 也快了约 2.4 倍。`lld` 倾向于在内存中并行处理节区数据，因此速度最快但匿名内存占用最高；`mold` 直接通过内存映射写入输出文件，常驻内存仅为 10 MB。对于百 MB 量级的项目，三者的绝对耗时都在几百毫秒以内，但在调试信息达到 GB 级的大型工程中，这 2 到 4 倍的差距会放大到秒级乃至更高。
2. **开启 LTO 后，链接器本身不再是时间瓶颈**：GCC LTO 下 `bfd` 和 `mold` 都用了约 11.9 秒，Clang ThinLTO 下 `lld` 和 `mold` 都用了约 9.3 秒。原因是这一阶段 95% 以上的时间花在编译器的链接期优化中——GCC 由 `liblto_plugin.so` 驱动 `lto1` 进行全程序分析与代码生成，Clang 则由链接器进程内的 LLVM LTO 后端对各模块执行跨模块优化。真正属于符号解析和写入 ELF 文件的时间只占很小一部分。此时更换链接器的主要收益体现在内存占用上（例如 ThinLTO 下 `mold` 的 RSS 约 56 MB，`lld` 约 344 MB）。
3. **最终产物内容几乎一致**：在相同的编译器与 LTO 配置下，不同链接器生成的 `.text` 大小差异仅在百余字节（来自 PLT 桩指令布局和对齐填充），不影响程序运行性能。

## 总结

综合这几组实验，可以看出 GCC 与 Clang 在默认优化策略上的不同侧重：

- **GCC** 倾向于根据调用上下文生成特化函数副本，并对结构规整的数值或像素循环做较充分的展开；对 `sincos` 等数学库调用的合并优化在默认 `-O3` 下即已开启；其 LTO 采用全程序摘要分析加分区优化的架构，以较低的内存占用实现了明显的代码裁减。
- **Clang** 的循环规范化流程对非标准控制流的兼容性更好，在机器生成的代码上更容易触发循环向量化；内联策略相对保守，全量 `-O3` 编译速度较快（在本次 C++ 测试中比 GCC 快约 21%），默认产物较为紧凑；其 ThinLTO 保留了模块边界，适合需要增量构建缓存的大型工程。

对于笔者维护的这类主要计算工作在系统动态库中完成的应用，两种编译器带来的运行耗时差异都在个位数百分比之内。在工程实践中，为代码量较大的 C++ 项目开启 LTO（例如打包时使用 GCC `-flto=auto` 或 Clang `-flto=thin` 配合 lld）能获得明确的体积收益；如果需要进一步缩短运行时间，基于真实负载的 PGO、算法本身的缓存局部性优化，以及启用系统库的硬件加速能力，通常比更换编译器更有效。
