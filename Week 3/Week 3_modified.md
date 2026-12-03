Task 1

### Linux 系统启动流程

本次在 QEMU 模拟的双核 Cortex-A9 上启动 Linux 6.12。串口从第一条内核消息一直记录到 BusyBox 的命令提示符。

* 内核启动过程：

QEMU 把压缩内核 zImage 和设备树 DTB 放入内存。ARM 启动代码调用 decompress\_kernel() 解压内核，建立初始页表并打开内存管理单元（MMU），随后跳到通用入口 start\_kernel()。

* 内核启动的后续流程：

start\_kernel() 调用 setup\_arch() 识别板型、安排内存，随后初始化调度器、中断和控制台。最后，rest\_init() 创建 PID 1。此时 PID 1 执行的还是内核函数 kernel\_init()，它通过 kernel\_init\_freeable() 启动第二个 CPU，并运行内置驱动的初始化函数。

* 根目录：

存储驱动识别出模拟 SD 卡 mmcblk0。启动参数 root=/dev/mmcblk0 指定它作为根设备，prepare\_namespace() 等待设备就绪，再调用 mount\_root() 挂载 ext4。串口随后打印“VFS: Mounted root (ext4 filesystem) on device 179:0.”。

* 进入命令行：

根目录就绪后，kernel\_init() 通过 run\_init\_process() 和 kernel\_execve() 执行 /sbin/init。BusyBox 的 init 按 /etc/inittab 先运行启动脚本 rcS，再在串口 ttyAMA0 上启动 /bin/sh。/proc/1/exe 指向 /bin/busybox，uname -a 返回 armv7l，说明系统已经可以执行用户侧命令。

* 从根设备到第一个用户进程
* 挂载根盘
init/main.c

1591  if (init_eaccess(ramdisk_execute_command) != 0) {
1592      ramdisk_execute_command = NULL;
1593      prepare_namespace();
1594  }

ramdisk_execute_command 默认为 /init。kernel_init_freeable() 检查初始内存文件系统里能否执行它；返回非零，就清除这个候选程序，转入 prepare_namespace()。这也是本机要先找 SD 卡的原因：后面要运行的 /sbin/init 存放在卡上的 ext4 文件系统里。

* rootwait 等待
init/do_mounts.c

 489  if (root_wait)
 490      wait_for_root(saved_root_name);
 491  mount_root(saved_root_name);

第 19 行启动日志给出 root=/dev/mmcblk0 和 rootwait。前者提供 saved_root_name，后者让 root_wait 条件成立。设备早已就绪时可直接继续。日志第 156 行识别出 mmcblk0，第 182 行报告根文件系统已挂载，主次设备号为 179:0。

* 如何确认 PID 1 已进入用户态
init/main.c
1382  argv_init[0] = init_filename;
1383  pr_info("Run %s as init process\n", init_filename);
1390  return kernel_execve(init_filename, argv_init, envp_init);

run_init_process() 先打印文件名，再调用 kernel_execve() 装入程序。因此日志第 185 行只表明内核准备执行 /sbin/init。真正能验证结果的是第 194–197 行：PID 1 的进程名为 init，可执行文件指向 /bin/busybox。PID 仍然是 1，执行的代码已换成了 BusyBox。



Task 2 （1）

### 以 I²C 为例，看 Linux 驱动模型框架

实验板用 I²C 控制显示发送器 SiI9022。要写入它的一个寄存器，系统需要明确：①这块芯片接在哪里；②应该怎样把数据传送过去。

* 设备和驱动的分工：

Linux 用 i2c\_adapter 表示一条总线，用 i2c\_client 表示这条总线上某个地址的设备。控制器驱动负责收发数据，芯片驱动负责解释寄存器。0 号总线上地址为 0x39 的设备，在 Linux 中记作 0-0039。

* 内核的工作：

设备树用 arm,versatile-i2c 标明控制器型号。平台总线匹配到控制器驱动后，i2c\_versatile\_probe() 映射寄存器并注册 adapter。接着，of\_i2c\_register\_devices() 遍历该总线的子节点，读出 reg 中的地址，为每个设备创建 client。

* 芯片驱动：

I²C 核心用子节点的 compatible 与驱动的匹配表比对。匹配 sil,sii9022 后，核心调用 sii902x\_probe()。驱动准备供电、访问寄存器并核对芯片 ID；整个 probe 成功返回后，设备与驱动完成绑定。此后，芯片驱动发起读写，由 adapter 的传输函数操作时钟线 SCL 和数据线 SDA。

* 串口记录：

日志中出现 i2c 0-0039，说明内核已为该地址创建设备。另一条 sii902x 0-0060 供电提示说明驱动已开始探测同一总线上的 0x60 接口。


* 追踪一个 I²C 地址
* 从 reg 到设备对象
drivers/i2c/i2c-core-of.c

  35  ret = of_property_read_u32(node, "reg", &addr); 
  51  info->addr = addr; 
  78  client = i2c_new_client_device(adap, &info);

drivers/i2c/i2c-core-base.c

 966  client->adapter = adap; 
 970  client->addr = info->addr;
以 DVI 总线的发送器为例：of_i2c_get_board_info() 从节点的 reg 读出 0x39，写进 info.addr。调用者把这份描述和适配器一起交给 i2c_new_client_device()，后者把两项都保存到 client。日志第 87 行的 0-0039 也就不难理解了：0 是总线号，0039 是地址。

* 匹配后检查芯片
drivers/gpu/drm/bridge/sii902x.c

1214  { .compatible = "sil,sii9022", },

drivers/i2c/i2c-core-base.c

 146  if (i2c_of_match_device(drv->of_match_table, client)) 
 147      return 1; 
 587      status = driver->probe(client);
节点的兼容串包括 sil,sii9022，正好命中驱动表。第 146–147 行返回 1 表示匹配；随后 i2c_device_probe() 在第 587 行调用驱动自己的 probe，把刚才的 client 传进去。本板进入 sii902x_probe()，它准备寄存器访问和电源，最后返回 sii902x_init() 的结果。

* 读到什么才能识别出芯片
drivers/gpu/drm/bridge/sii902x.c

1070  ret = regmap_bulk_read(sii902x->regmap, SII902X_REG_CHIPID(0),
1071                 &chipid, 4);
1077  if (chipid[0] != 0xb0) {
1080      return -EINVAL;
1081  }
驱动读 4 字节芯片 ID，通信出错时直接返回错误。读成功后还要检查首字节，只有等于 0xb0 才继续初始化。日志第 117–118 行记录的是同一总线上另一个地址 0-0060 获取电源时的提示；说明 probe 已启动。




Task 2 （2）

### DTS 的作用与 DTB 的解析过程

设备树用来描述一块板上有哪些硬件、它们接在哪里。DTS 是我们能读写的源文件，编译后得到 DTB。QEMU 在启动时把 DTB 交给 ARM 内核。



* 为什么引入设备树：

同一款 CPU 可以装在不同的板上，外设地址、中断和接线也会变化。以前这些差异常写在各块板的 C 初始化代码里。用 DTS 单独描述接线后，只要内核已有相应驱动，换板时就可以沿用内核和驱动，只更换 DTB。



* 怎样读一个设备节点：

以板上的 dvi-transmitter@39 为例：它位于 I²C 控制器节点下面，所以 reg = <0x39> 表示它在这条总线上的地址。compatible 列出芯片兼容型号，供内核选择驱动。同一个 reg 写在控制器节点上，则按上一级总线的规则描述寄存器窗口的位置和大小。



* DTB 在Kemel启动的哪个过程被解析：

在 Linux 6.12 的 ARM 启动路径中，start\_kernel() 调用 setup\_arch()，再进入 setup\_machine\_fdt()。其中 early\_init\_dt\_verify() 检查 DTB 头，of\_flat\_dt\_match\_machine() 按根节点的 compatible 选择板型，early\_init\_dt\_scan\_nodes() 读取启动参数和内存范围。此时内核直接读取扁平的二进制树。

稍后，setup\_arch() 调用 unflatten\_device\_tree()，把 DTB 展开为内核可遍历的节点树。到了驱动初始化阶段，内核才沿树创建控制器设备；I²C 控制器注册后，I²C 核心再创建它的子设备。串口先打印板型 V2P-CA9，随后才出现设备 0-0039，对应这两个阶段。


* 沿启动代码看设备树怎样生效
* 同一个 reg 两种读法
arch/arm/boot/dts/arm/vexpress-v2m.dtsi

276  v2m_i2c_dvi: i2c@16000 { 
278      reg = <0x16000 0x1000>; 
279      #address-cells = <1>; 
280      #size-cells = <0>; 
282      dvi-transmitter@39 { 
283          compatible = "sil,sii9022-tpi", "sil,sii9022";
284          reg = <0x39>;
控制器自己的 reg 由上一级总线解释：0x16000 是偏移，0x1000 是寄存器窗口长度。控制器再用 #address-cells 和 #size-cells 规定子节点格式：一个地址、零个长度。所以子节点的 0x39 就是 I²C 地址，compatible给出的是驱动可以匹配的型号。

* 通过只读扁平树决定板型
arch/arm/kernel/devtree.c

 203  if (!dt_virt || !early_init_dt_verify(dt_virt)) 
 204      return NULL; 
 206  mdesc = of_flat_dt_match_machine(mdesc_best, arch_get_next_mach); 
 232  early_init_dt_scan_nodes();
start_kernel() 经 setup_arch() 进入这里。dt_virt 指向传入的 DTB；指针为空或头部校验失败时，函数直接返回。通过校验后，内核按根节点的 compatible 选取机器描述，再扫描 /chosen 和内存节点。日志第 6、13、19 行分别给出了板型 V2P-CA9、可用内存区间和启动参数。

* 展开节点后再进入设备枚举
drivers/of/fdt.c

1235  __unflatten_device_tree(fdt, NULL, &of_root,
1236              early_init_dt_alloc_memory_arch, false);
1239  of_alias_scan(early_init_dt_alloc_memory_arch);
在 ARM 的 setup.c 中，第 1112 行调用 setup_machine_fdt()，第 1172 行才调用 unflatten_device_tree()。上面这段代码把展开后的根节点存入 of_root，并处理 /aliases。再往后，控制器驱动注册适配器，I²C 核心才能沿这棵树创建子设备。

