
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




