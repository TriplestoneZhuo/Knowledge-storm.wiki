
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









