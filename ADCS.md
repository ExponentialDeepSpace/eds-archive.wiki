# ADCS
`Attitude Determination and Control System (ADCS)`

    A: 为什么要将 ADCS 系统独立出来？
    Q: 考虑到 tms570 相当于单核处理器，与 cFS 处在同一个 SoC 下可能算力和实时性不足。另外，当各个子系统都使用基于 RTEMS 的开发时，可以根据实际的算力合并不同子系统的任务在一个 SoC 上处理。所以子系统是逻辑上的，不一定是物理上的。


# 器件

## MEMS IMU
1. ADI ADIS16505