# RM 电控组学习

我从 STM32 点灯、编码器测速和平衡小车开始学电控，最近在 FreeRTOS 上练习任务协作和共享资源保护。这里按学习阶段保留自己的实验、问题和验证记录。

**当前进度 · FreeRTOS 已学到互斥锁**

[220 页图文合订版](https://raw.githubusercontent.com/wangyizhi22/rm-control-learning/main/freertos/FreeRTOS-complete.pdf)　·　[看图复习](freertos/gallery.md)　·　[比喻索引](freertos/recall.md)　·　[按问题阅读](freertos/README.md)　·　[我的实验复盘](freertos/learning-log.md)　·　[勘误与查证](freertos/07-review.md)

### 我在开发板上遇到的三个问题

- [按键切换了光标，为什么发送的却是同一个事件位？](freertos/05-events.md)
- [串口能显示文字，为什么队列仍可能读越界？](freertos/03-queues.md)
- [两个任务都做了一百万次自增，结果为什么还可能不到两百万？](freertos/06-mutex.md)

早期外设和平衡车使用 STM32F103C8T6、macOS、VS Code 和 ARM GCC。FreeRTOS 阶段使用 STM32F103RC 学习板、Ubuntu 和 STM32CubeIDE。两个阶段的时钟、引脚和工具配置分开记录。

## 目录结构

| 目录 | 内容 |
|---|---|
| [`c-language/`](c-language/) | C 语言基础练习。从变量、运算符、分支循环，到函数、指针、结构体、数组与排序，每个知识点一个 `.c` 文件，都带中文注释 |
| [`c-language/指针数组专项训练/`](c-language/指针数组专项训练/) | 指针 + 数组专项练习（1-1 ~ 1-6）：题目、带思路/易错点注释的解答、手写学习笔记和 `编译检查.sh`（ASan 一键编译运行） |
| [`register-blink/`](register-blink/) | 裸机寄存器版点灯。不依赖 HAL，直接操作寄存器，用来理解「点灯到底发生了什么」 |
| [`hal/`](hal/) | CubeMX + HAL 库外设练习，一个功能一个工程：GPIO、按键消抖、自写延时、PWM 呼吸灯、SPI、I2C、ADC 定时器触发 / 规则通道转换等。附带 `_模板/`（EIDE 工程的初始化脚本和配置模板） |
| [`balance-car/`](balance-car/) | 平衡小车主项目（HAL 版）。含编码器测速、PWM 调速、电池 ADC 采集、串口通信、PID 等模块，以及[烧录说明](balance-car/烧录说明.md)和[学习路线图](balance-car/学习路线图.md) |
| [`mpu6050control/`](mpu6050control/) | 单电机闭环与姿态控制实验，配合串口调试 |
| [`freertos/`](freertos/) | 147 页原笔记与章末解析、54 张课程截图索引、十图精读、34 个实验问题和学习日志 |

### `balance-car/` 内部结构

```
balance-car/
├── Core/           CubeMX 生成的骨架 + main.c 主逻辑
├── MyLib/      自写基础库：延时 delay、按键 button、定点数学 qmath
├── User/       业务层：app_bat 电池 / app_button 按键 / app_encoder 编码器
│                / app_pwm 电机调速 / app_usart2 串口
├── Test/       各模块的测试代码
├── balance_car_hal.ioc    CubeMX 工程配置（引脚、外设、时钟都在这里）
├── platformio.ini         PlatformIO 构建配置
└── 烧录说明.md / 学习路线图.md
```

---

## 学习进度

对照课程章节，做过一节勾一节：

- [x] 点灯（寄存器版 + HAL 版）
- [x] 自实现毫秒延时、按键消抖
- [x] PWM 呼吸灯
- [x] SPI / I2C 通信
- [x] ADC 采集（规则通道 + 定时器触发）
- [x] 电池电压采集与电源指示
- [x] 电机 PWM 调速
- [x] 编码器位置测量 → 减速比 → M 法测速 → T 法测速
- [x] MPU6050 姿态解算
- [x] PID 控制器
- [x] 倒立摆串级 PID
- [x] 速度环
- [x] 遥控器
- [x] FreeRTOS 主线：任务调度、内存、信号量、队列、软件定时器、事件组与互斥锁
- [ ] 后续仪器实验与电控复测，按实际完成情况补记

---

## 怎么编译

**`hal/` 里的工程**：用 STM32CubeMX 打开对应的 `.ioc` 重新生成代码，或用 Keil MDK 打开工程。

**`balance-car/`**：装好 PlatformIO 后，在 `balance-car/` 目录下：

```bash
pio run        # 编译
pio run -t upload   # 烧录（需要接好 ST-Link / J-Link）
```

**`c-language/`**：随便哪个 C 编译器都行，例如

```bash
gcc 冒泡排序.c -o 冒泡排序 && ./冒泡排序
```

---

## 仓库范围

早期 HAL 工程按各自的构建说明获取依赖，部分目录需要用 CubeMX 重新生成驱动。已有的 `mpu6050control/Drivers/` 保留了该工程的厂商文件，使用时请遵循相应许可。

FreeRTOS 合订版保留原笔记中的课堂截图、比喻和视频时间码，补充个人实验复盘与勘误。课程作者为铁头山羊，详见[出处与技术资料](freertos/07-review.md)。未上传 FreeRTOS 课程工程、驱动、固件或视频文件。
