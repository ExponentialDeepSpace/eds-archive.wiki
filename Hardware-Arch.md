# TMS570 最小系统

1. SoC: tms570lc4357[^1, ^1.1]
1. MRAM: MR4A16BCMA35[^1]
1. microSD: [^2][^3]
1. ext watchdog
1. burn wires? [^2]
5. Power supply
  - power management LT3082, LT8610, and LT8613 [^4]
    - [LT3082](https://www.analog.com/media/en/technical-documentation/data-sheets/3082f.pdf): 200mA Single Resistor Low Dropout Linear Regulator
    - [LT8610](https://www.analog.com/media/en/technical-documentation/data-sheets/8610fa.pdf): 42V, 2.5A Synchronous Step-Down Regulator with 2.5µA Quiescent Current
    - [LT8613](https://www.analog.com/media/en/technical-documentation/data-sheets/lt8613.pdf): 42V, 6A Synchronous Step-Down Regulator with Current Sense and 3µA Quiescent Current
  - LET protection
    - MAX4373 + Si4465DY
    - [空间信息系统COTS技术下的抗辐射设计.pdf](https://github.com/ExponentialDeepSpace/eds-archive/files/11189265/COTS.pdf)
7. 无源元件 [^5]
  - 陶瓷电容
    - X7R mlcc, -55~+125C, +-15%, 容量随电压非线性
    - NPO, 30ppm
  - 固态电解电容 -55~+125C
  - 贴片电阻, -55~+125C, 25~100ppm
  - 合金电阻, 猛铜贴片电阻, 50~100ppm, mOhm ~ Ohm

References:

- [^1]: [Low Cost Radiation Hardened Software and Hardware Implementation for CubeSats](https://github.com/ExponentialDeepSpace/eds-archive/files/9493849/Low.Cost.Radiation.Hardened.Software.and.Hardware.Implementation.for.CubeSats.pdf)
  - [^1.1]: [Preparation of COTS TMS570 MCU for use in Ionizing Radiation Environments_radecs.2016.8093205.pdf](https://github.com/ExponentialDeepSpace/eds-archive/files/10983258/Preparation.of.COTS.TMS570.MCU.for.use.in.Ionizing.Radiation.Environments_radecs.2016.8093205.pdf)
- [^2]: [PyCubed: An Open-Source, Radiation-Tested CubeSat Platform Programmable Entirely in Python](https://github.com/ExponentialDeepSpace/eds-archive/files/9493851/PyCubed.An.Open-Source.Radiation-Tested.CubeSat.Platform.Progra.pdf)
- [^3]: [TID Tolerance of Popular CubeSat Components](https://github.com/ExponentialDeepSpace/eds-archive/files/9493856/TID.Tolerance.of.Popular.CubeSat.Components.pdf)
- [4]: [Iris Radio (Deep-space radio for CubeSat missions) | PSB (Power Supply Board)](https://www.eoportal.org/satellite-missions/iris-radio#telecom-interface-overview)
- [5]: [固态电容 | 立创商城-专业的电子元器件现货采购平台](https://so.szlcsc.com/global.html?k=MLCC)
- [6]: [金属 贴片电阻 mΩ | 立创商城-专业的电子元器件现货采购平台](https://so.szlcsc.com/global.html?k=%25E9%2587%2591%25E5%25B1%259E%2520%25E8%25B4%25B4%25E7%2589%2587%25E7%2594%25B5%25E9%2598%25BB%2520m%25CE%25A9)

# Power stage

## GaN

带驱动器合封
- [EPC2152](https://epc-co.com/epc/Portals/0/epc/documents/application-notes/How2AppNote017%20Design%20Compact%20Low-voltage%20BLDC%20Motor%20Drive%20Inverter%20GaN%20ePower%20Stage.pdf)
- [LMG5200](https://www.ti.com.cn/tool/cn/TIDA-00909)
  - https://www.ti.com.cn/cn/lit/ug/tiduce7b/tiduce7b.pdf
  - https://www.ti.com/lit/ds/symlink/lmg5200.pdf
  - https://www.ti.com.cn/cn/lit/ds/symlink/lmg5200.pdf

## General

### MOSFET

Si P&NMOS

Full bridge
- [AONL32328](https://aosmd.com/sites/default/files/res/data_sheets/AONL32328.pdf) DFN4x3A, 30V, -7A, 45mOhm, VGS(th) < -1.3V (need radhard data)

Half bridge
- [AO4616](https://atta.szlcsc.com/upload/public/pdf/source/20170620/1497944849629.pdf) SO8, 30V, -7A, 40mOhm, VGS(th) < -1.4V (need radhard data)
- [AO6602](https://aosmd.com/sites/default/files/res/data_sheets/AO6602.pdf) TSOP-6, 30V, -2.7A, 95mOhm, VGS(th) < -1 ~ -1.4V (need radhard data)

### Driver

<!--- ![hTWGwEn5oN](https://user-images.githubusercontent.com/1320252/231128177-b783aa4f-dec9-4cfc-ac2a-772723e6924b.jpg) --->

Integrated FET drivers (need radhard data)
- https://www.ti.com/motor-drivers/brushless-dc-bldc-drivers/bldc-drivers/products.html#89=Integrated%20FET
- [DRV8311](https://www.ti.com/lit/ds/symlink/drv8311.pdf) Three-Phase PWM Motor Driver, 3~20V, 5A Peak, HS+LS 450mOhm@3V, 1A, 150℃
- [DRV8313](https://www.ti.com/lit/ds/slvsba5b/slvsba5b.pdf) Triple Half-H-Bridge Driver IC, 8~60V, 2.5A max@24 V, 25°C
- [MCF8316A](https://www.ti.com/lit/ds/symlink/mcf8316a.pdf) MCF8316A Sensorless FOC Integrated FET BLDC Driver, 4.5~35V, 8A, VQFN40
  - https://dev.ti.com/gallery/view/BLDC/MCF8315A_GUI/ver/1.0.0/

MOS driver latch immunity site:infineon.com
![image](https://user-images.githubusercontent.com/1320252/230889232-121bc654-00b3-40fe-803f-e15a34a9aefb.png)

- [IRS2308](https://www.infineon.com/dgdl/Infineon-IRS2308-DataSheet-v01_10-EN.pdf) Iout ~ 300mA
- [IR2110](https://www.infineon.com/dgdl/Infineon-IR2110-DataSheet-v01_00-EN.pdf) Iout = 2A
- https://www.infineon.com/dgdl/Infineon-Space_power_management_solutions-ProductSelectionGuide-v01_01-EN.pdf

DRV8301 (待评估选型）
- https://www.ti.com/lit/ds/symlink/drv8301.pdf
- https://www.ti.com/lit/ug/slvu974/slvu974.pdf

# 导航授时系统

- [GS50 GNSS Navigation](http://gnssmart.com/wp-content/uploads/2021/07/GranStal_Solutions_GNSSINS_Brochure_Ver4.1.2021_EN-1.pdf)

# 可靠性设计

![image](https://github.com/ExponentialDeepSpace/eds-archive/assets/1320252/350eb499-8358-46a8-a96b-1df49852fc2f)
- Fig. [PyCubed: An Open-Source, Radiation-Tested CubeSat Framework Programmable Entirely in Python](https://digitalcommons.usu.edu/cgi/viewcontent.cgi?filename=0&article=4364&context=smallsat&type=additional0)
- [NASA Small Satellite Reliability Initiative Knowledge Base](https://s3vi.ndc.nasa.gov/ssri-kb/)
- https://www.nasa.gov/smallsat-institute/reliability-initiative
  - https://www.nasa.gov/smallsat-institute/reliability-working-group-4
    - https://www.nasa.gov/sites/default/files/atoms/files/smallsat_reliability_tim_summary.pdf
      - [smallsat_reliability_tim_summary.pdf](https://github.com/ExponentialDeepSpace/eds-archive/files/12245085/smallsat_reliability_tim_summary.pdf)
    - https://www.nasa.gov/sites/default/files/atoms/files/14-15_feb_2017_tim_observations_and_takeaways1.pdf
      - [Small Satellite Reliability Technical Interchange Meeting (TIM-4)_14-15_feb_2017_tim_observations_and_takeaways1.pdf](https://github.com/ExponentialDeepSpace/eds-archive/files/12245099/Small.Satellite.Reliability.Technical.Interchange.Meeting.TIM-4._14-15_feb_2017_tim_observations_and_takeaways1.pdf)
- [Reliability of CubeSats - Statistical Data, Developers' Beliefs and the Way Forward](https://digitalcommons.usu.edu/smallsat/2016/TS10AdvTech2/4/)
  - https://digitalcommons.usu.edu/cgi/viewcontent.cgi?article=3397&context=smallsat


# 参考设计

- [A Guide to CubeSat Mission and Bus Design](https://pressbooks-dev.oer.hawaii.edu/epet302/)
  - [2.3 Requirements](https://pressbooks-dev.oer.hawaii.edu/epet302/chapter/2-3/)
- [PyCubed: An Open-Source, Radiation-Tested CubeSat Framework Programmable Entirely in Python](https://digitalcommons.usu.edu/cgi/viewcontent.cgi?filename=0&article=4364&context=smallsat&type=additional0)
  - https://github.com/pycubed/hardware
    - https://vr3x.space/hardware/mainboard-v05
    - https://vr3x.space/hardware/batteryboard-v01
