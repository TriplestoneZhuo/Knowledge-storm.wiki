
***
Infineno TC3xx系列MCU学习
> Start Time：2024/4/19
***

# 1. 中断系统
参考文档：[英飞凌Aurix2G TC3XX 中断系统IR模块详解](https://zhuanlan.zhihu.com/p/677768584)

# 2. MCMCAN模块

## 1. 怎么实现报文filter？
参考文档：[Autosar CAN开发11-2(硬件、软件滤波（FilterMask/FilterCode、BasicCan、FullCan）、CAN控制器配置对应芯片手册)](https://blog.csdn.net/qq_41848098/article/details/132890808)
## 2. EB配置
参考文档：[英飞凌AURIX 2G 系列MCU关于外设模块MCMCAN的实现原理及对应MCAL(EB Tresos)配置项详细讲解](https://blog.csdn.net/weixin_46176506/article/details/132438975)
参考文档：[【MCAL】TC397+EB-tresos之CAN配置实战 - (CAN/CANFD)](https://blog.csdn.net/geek_liyang/article/details/136411740)
## 3. Message Ram？
参考文档：https://m.elecfans.com/article/2250168.html
## 4. AUTOSAR架构的CAN Interface？
参考文档：[CAN通讯系列--AUTOSAR架构的CAN Interface7](https://zhuanlan.zhihu.com/p/268430023)
## 5. CAN FD配置？
参考文档：[英飞凌TC3xx_MCMCAN(二)](https://blog.csdn.net/djkeyzx/article/details/130110911)

# 3. SOTA

## 1. UCB 
### 1. UCB划分

### 2. UCB操作
* 擦除操作
<br>A single UCB logical sector may be erased with one erase command triggered via Host Command Interpreter. Separate erase commands are required to erase multiple UCB logical sectors. 《手册6-12》
> Host Command Sequence Interpreter 《手册6-24》
> * The DMU executes command sequences on all PFLASH banks, DFLASH0 and DFLASH1 when DFLASH1 is not HSM exclusive.
> * The Host command sequence interpreter decodes write accesses to the DFLASH0 address range in the memory map segment A.
> * Any on chip bus master can perform command sequences via the Host Command Sequence Interpreter. 

### 3. 相关寄存器

#### 1. MARKERLx(UCB_SWAP_ORIG_MARKERLx)  -- 《手册6-196》
> Determines the system address map used by the current running application: Bmhd会根据该寄存器的值跳转A分区/B分区
>> * Swap：0x00000000表示擦除状态（不必关心），0x00000055表示映射A分区，0x000000AA表示映射B分区。需要注意，**Swap必须是erased或有效值，否则SSW将陷入死循环，芯片锁死**。

![image](https://github.com/user-attachments/assets/b8be2930-278d-4719-a97f-6f93a865ee14)
![image](https://github.com/user-attachments/assets/3c9e912f-96a2-41d1-83c1-1458650b9b69)

#### 2. MARKERHx(UCB_SWAP_ORIG_MARKERHx)  -- 《手册6-197》
> * Holds the 32-bit system address of the corresponding MARKERLx.SWAP UCB_SWAP entry confirming its validity. 
> * For safety purposes this is checked by the startup software before the address map is installed. 
> ---
> MARKERH寄存器保存MARKERL寄存器的地址，Bmhd通过加载MARKERH寄存器的值校验MARKERL是否有效。
>> * ADDR：0x00000000表示擦除状态（不必关心），0xxxxxxxxx表示MARKERL的地址。需要注意**地址无效或不为擦除状态时，SSW将陷入死循环，芯片锁死**。

![image](https://github.com/user-attachments/assets/db0bb109-fdce-402a-a4f6-99e786165e64)

#### 3. CONFIRMATIONLx(UCB_SWAP_ORIG_CONFIRMATIONLx)  -- 《手册6-197》
> * This holds the confirmation code of the address map configured in the previous SWAP MARKERL/H. 
> * A valid codeindicates that the above configuration of the address map can be installed by the startup software in the
SCU_SWAPCTRL register.  
> ---
> CONFIRMATIONL寄存器指示MARKERH/MARKERL的值是否可用，SSW通过判断CONFIRMATIONL的值从而加载映射地址配置至SCU_SWAPCTRL寄存器中。
> * CODE：0x00000000表示erased擦除状态（不必关心），0x57B5327F表示comfirmed状态，指示映射地址配置有效。需要注意，**CODE必须是erased或comfirmed，否则SSW将陷入死循环，芯片锁死**。

![image](https://github.com/user-attachments/assets/274f57fb-c883-4656-831b-2287dd8be7cc)

#### 4. CONFIRMATIONHx(UCB_SWAP_ORIG_CONFIRMATIONHx)  -- 《手册6-197》
> * Holds the 32-bit system address of the corresponding CONFIRMATIONLx.CODE UCB_SWAP entry confirming itsvalidity. 
> * This is checked by startup software before the MARKER regions are read.
> * The address map is installed only if this address matches the actual address of this location.
> ---
> CONFIRMATIONH寄存器保存CONFIRMATIONL寄存器的地址，Bmhd通过加载CONFIRMATIONH寄存器的值校验CONFIRMATIONL是否有效。
> * ADDR：0x00000000表示擦除状态（不必关心），0xxxxxxxxx表示CONFIRMATIONL的地址。需要注意，**地址无效或不为擦除状态时，SSW将陷入死循环，芯片锁死**。

![image](https://github.com/user-attachments/assets/a50459ae-5b2a-4db5-a118-064c8ea79698)

*  SWAPCTRL(Address Map Control Register)  -- 只读寄存器，《手册9-72》
> Provides the capability for firmware to install the currently used address map.
> * ADDRCFG：当前配置的映射地址，A分区/B分区

![image](https://github.com/user-attachments/assets/f3d6307d-9c65-4b2c-b005-552cf5259383)

<br>A single UCB logical sector may be erased with one erase command triggered via Host Command Interpreter. Separate erase commands are required to erase multiple UCB logical sectors. 《手册6-12》
> Host Command Sequence Interpreter 《手册6-24》
> * The DMU executes command sequences on all PFLASH banks, DFLASH0 and DFLASH1 when DFLASH1 is not HSM exclusive.
> * The Host command sequence interpreter decodes write accesses to the DFLASH0 address range in the memory map segment A.
> * Any on chip bus master can perform command sequences via the Host Command Sequence Interpreter. 

## 2. Flash操作 
### 1. 擦除
#### 1. 最小擦除单位 
> 以logic sector为单位进行擦除
* DFlash0_EEPROM：通过MCAL进行擦除，一次擦除2K/4K 《手册6-10》

![image](https://github.com/user-attachments/assets/88868286-3fb0-49de-965b-96e5a0d0fb34)

![image](https://github.com/user-attachments/assets/57a0273a-30c0-490a-821a-b5f2d9e07425)

* DFlash0_UCB：通过Flash Command擦除，每次至少擦除512K 《手册6-11》
![image](https://github.com/user-attachments/assets/832ef53e-c487-4766-95e0-05a7d2c05679)

#### 2. 参数 --《手册P312 - P315》 
* PFlash 最大擦写次数

| PFlash physical sector(N<sub>EP</sub>) | PFlash logical sector(N<sub>ERP</sub>) |
| --- | --- |
| 1000 | 16000 | 

* UCB 最大擦写次数

| per UCB | all UCBS |
| --- | --- |
| 100| 500 | 

&nbsp;&nbsp;在耐久度Endurance范围内，UCB与PFlash数据保留时间Retention Time至少为20年。
![image](https://github.com/user-attachments/assets/99a62c77-bbfa-4289-a70b-aa2dc0019e3e)

#### 3. 擦除命令
使用DMU的命令序列实现擦除操作。

* Erase Logical Sector Range
• STAA50_H_, SA

• STAA58_H_, xxnn_H_

• STAAA8_H_，xx80_H_

• STAAA8_H_，xx50_H_

执行该命令时，必须满足以下条件：
* **不能跨Physical sector执行擦除操作**
* 单个命令擦除pflash的逻辑段范围需<=512K字节
* 单个命令擦除Dflash的逻辑段范围需<=256K字节（Single Ended mode）
* 单个命令擦除Dflash的逻辑段范围需<=512K字节（Complement Sensing mode）
* 单个命令擦除UCB逻辑段数量为1

## 3. 流程
> 芯片手册1.5节 Software over the Air(SOTA)给出了Swap的第一次配置和升级切换的流程图，在实现时对某些具体细节的不清楚，导致锁死了几块板子。下面将针对具体细节做描述。
 
### 1. Initial device configuration for SOTA（初始化配置）
> 在具体实现时，忽略HSM的配置操作

![image](https://github.com/user-attachments/assets/29dba6d0-8b4b-42a8-b1b8-3b4e36117b7b)

* 通过MemTool工具将应用代码烧录至芯片bank A（pflash 0）中；
&nbsp;&nbsp; > * bank A和bank B的代码使用一份链接文件即可，生成的hex文件可通过hexview软件修改地址

***

* 配置UCB_SWAP代码
> * 仅需配置第一个swap entry，markerl0配置为0x00000055，markerH0配置为markerl的地址，confirmationl0配置为0x57B5327F，confirmationH0配置为confirmationl0的地址；其余的swap entry，pw部分均配成00000000即可。
> * UCB_SWAP段中的confirmation一定需要配置成0x43211234或者0x57B5327F（开发阶段强烈建议配成0x43211234），如果orig和copy中confirmation不为这两个值，芯片将会锁死。
> * UCB_SWAP段的所有寄存器属于用户配置寄存器，第一次配置时，可根据芯片手册创建结构体，从而构建全局变量，生成的hex文件单独通过Memtool烧录。

* 配置UCB_OPT0代码
> * 配置OTP0代码主要是配置SWAPEN这一位（看芯片手册疑惑，SWAPEN属于rh寄存器，为什么还要手动置位呢？试验证明，需要置这一位），将PROCONTP这个寄存器置为0x00030000即可。
> * 仍需注意，UCB_OPT0段中的confirmation一定需要配置成0x43211234或者0x57B5327F（开发阶段强烈建议配成0x43211234）。
> * UCB_OPT0段的所有寄存器属于用户配置寄存器，第一次配置时，可根据芯片手册创建结构体，从而构建全局变量，生成的hex文件单独通过Memtool烧录。我实际一起下载UCB_SWAP和UCB_OPT0，orig和copy均建议写入。

### 2. Runtime SWAP configuration（升级时配置）

![image](https://github.com/user-attachments/assets/4a4cff8c-76a2-48c8-ab19-fbdfd1fac95a)

## 4. 难点
> 记录一下板子锁死的几个操作
* 第一次锁死：UCB_SWAP段全部擦除后，confirmation未写值，导致锁死；
* 第二次锁死：代码逻辑问题，切换时将MARKEL寄存器写为FFFFFFFF，导致锁死；
* 第三次锁死：代码逻辑问题，使用调试器观测，调试器无反应，遂点击复位，怀疑是ECC错误导致锁死；

### 2. UCB操作
* 擦除操作
<br>A single UCB logical sector may be erased with one erase command triggered via Host Command Interpreter. Separate erase commands are required to erase multiple UCB logical sectors. 《手册6-12》
> Host Command Sequence Interpreter 《手册6-24》







