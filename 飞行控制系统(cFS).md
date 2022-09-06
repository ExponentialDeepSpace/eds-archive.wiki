## 当前平台

1. RPi + Linux + cFS
2. [tms570](https://github.com/ExponentialDeepSpace/eds-archive/wiki/tms570%E6%9C%80%E5%B0%8F%E7%B3%BB%E7%BB%9F) + RTEMS + cFS

备选平台： BeagleBone + RTEMS + cFS

## RPi + Linux + cFS
### 优势
1. 快速开发，可以利用大量现有的 RPi / Linux 驱动
1. 成熟的环境 (OpenSatKit Pi-Sat)
1. 可以直接在 RPi / Linux 进行本地编译

### 不足
1. 与最终目标环境差别比较大
1. 非实时

## [tms570](https://github.com/ExponentialDeepSpace/eds-archive/wiki/tms570%E6%9C%80%E5%B0%8F%E7%B3%BB%E7%BB%9F) + RTEMS + cFS
### 优势
1. 最终目标平台，在开发过程中加深对系统理解

### 不足
1. 缺乏所有驱动和谐
1. 移植工作量大