***
Autosar Os
> Start Time：2024/11/212
***

# 1. OS时间
## 1. 时间参数
> 表示从GPS时间起点开始计算的周数。

![image](https://github.com/user-attachments/assets/f1a64ff6-8a42-4b39-b615-e765c6d8a764)

以任务B说明：
* IPT：初始化等待时间。在这段时间任务已经加入调度表，但没获取到CPU资源。
* CET（CET1 + CET2 + CET3）：Core执行时间。这段时间是真正获取到CPU资源，但不含状态切换、被抢占的运行时间。
* PRE：被抢占时间。 
* GET：gross总执行时间。这段时间是任务包含状态切换、被抢占的运行时间。
* RT：response time。从active 到 terminal 时间。
* DT：delta time。两次start 的时间间隔。
* ST：slack time。剩下的 run-time。
* NST：net slack time。
