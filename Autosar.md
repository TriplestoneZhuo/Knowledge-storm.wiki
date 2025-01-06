***
Autosar学习笔记
> Start Time：2024/5/17
***
# 1. 存储模块
## * Fee
### EB配置
* instance：

# FIM模块
> FIM(Function Inhibition Manager)：功能抑制管理
## 模块介绍
### 功能介绍
FiM是一种功能降级的主要手段，提供以下功能：
* FiM模块提供一种用于功能抑制场景的功能降级策略，并且该功能抑制关系和条件能够配置；
* 可通过特定的FID来实现相应的功能降级策略；
* 功能降级可由Dem模块的Event或Component在FiM模块中根据降级需求完成映射（map FID）；
* FiM模块为BSW以及SW-C各模块提供了一种有效的降级手段(特定功能的降级或者抑制需要知道对应的FID)。

实现抑制功能的一般步骤：
1. 当SW-C或者BSW层发生故障发生时，会将故障即Event上报给到Dem模块；
2. 通过Dem内部的计算，当Event或Component发生状态变化时，Dem会告知FiM(触发式)，或者FiM也会通过Dem的接口来获取Event或Component的状态（轮询式）；
3. SW-C以及BSW层通过接口获取FID的permission做出相应的降级行为。
                        
举例说明：
* 前左防夹传感器SWC通过DEM的接口(Dem_SetEventStatus)设置防夹的event为Failed(故障)
* 通知到FIM模块.
* 前左车窗升降的SWC通过FIM的接口读取到了防夹传感器异常，此时就禁止车窗关闭。

综上，FiM模块主要功能：**获取来自Dem模块的Event Status，置位FiM模块的FID**。

### 依赖关系
基于下图（红色虚线表示上报故障Event，蓝色虚线表示广播FID状态），我们清楚了抑制场景可以通过Function Identifier(以下简称FID)来表示，某个抑制场景FID跟某个特定故障Event进行Mapping（即一对一关系），也可以是某个FID与多个Event进行Mapping（即一对多关系）。
![image](https://github.com/user-attachments/assets/9b9106ce-0d46-42cb-9e73-56a6610022a3)

下图描述了Event ID与FID之间的映射关系，其中Event ID也是软件内部给每个Event定义的编号：

![image](https://github.com/user-attachments/assets/a8b5493b-169e-4264-8aa5-c8436788275e)

由此可见，Event ID与FID之间可以实现1对1关系，即某个故障会导致功能层面某个抑制场景；同理，两者也可以是实现多对1关系，即某类events发生时，就都会导致同一功能抑制场景的发生。


