## IMPORTANT NOTICE!!! The ADC reference voltage used in the open-source PCB project may be REF3033 (3.3V) or REF3030 (3.0V). Please make absolutely sure that the reference voltage defined in the dcdc.h header file matches the component installed on the PCB!!!! Multiple teams have encountered this issue when reproducing the project.

### Why use REF3030? If the actual 3.3V supply voltage is below 3.3V, the REF3033 will not be able to output the correct voltage.


# 【Robomaster 2024】Supercapacitor Firmware Code and Open-Source Report - Great Lakes Union / University of British Columbia Pacific Spirit Team



In RoboMaster competitions, supercapacitor modules are used to exceed the chassis power limit. Through “valley filling and peak shaving,” the capacitor module uses surplus power to charge when actual power consumption is low and discharges when actual power consumption is high.


This supercapacitor uses a multiphase parallel four-switch open-source Buck-Boost architecture, with a maximum power of 1200W (20V/60A). The dynamic response time for current adjustment is on the order of tens to hundreds of microseconds. CAN communication is supported, and the communication protocol can be found in ``USER/Inc/cap_canmsg_protocal.h``. ``USER``folder。

#### You can find the detailed technical report, project documentation, and hardware test report in the attached documents.
 
#### The schematic and PCB project can be found on [立创开源平台（OSHWHUB）](https://oshwhub.com/ltyxh/psp-zhan-dui-duo-xiang-chao-dian)
#### Demo Video [演示视频-Bilibili](https://www.bilibili.com/video/BV1VtHreHE9r)

The project has been tested and verified on the robot.

## Quick Troubleshooting Checklist


1. Did you flash the correct firmware? Does the ADC reference voltage value in the firmware match the REF30xx installed on the board?
2. Check the soldering, paying particular attention to the DCDC, MOSFET drivers, and current-sense common-mode amplifiers. To rule out issues caused by soldering a single board, it is recommended to solder several PCBs at once.
3. The yield rate for manually soldering this project may not be very high, and the BOM has already been optimized for JLCPCB SMT costs. It is strongly recommended to use the PCB manufacturer's SMT assembly service. To reduce costs, you can have only the passive components assembled by SMT and manually solder a small number of higher-value components such as the MCU.
4. Does the fully charged voltage of the capacitor bank match the value defined in the firmware?
5. Pay attention to polarity when soldering the CAN connector. The polarity of the vertical and horizontal GH 2-pin connectors is reversed, so choose the version that meets your requirements.

## Changelog

``V1.2.2`` The version used for this open-source release. Several minor modifications were made, including the addition of an RC filter to the PWM signal. No further stability issues have occurred.

``V1.2.1`` Historical version, not open-sourced. The previous issues were suspected to have been caused by the auxiliary power supply DCDC, so an alternative DCDC solution was tested. The new solution had insufficient voltage tolerance, so the original solution continued to be used.

``V1.1/V1.2`` Historical versions, not open-sourced. Two-phase parallel architecture. LM5106 and UCC27201 were tested as driver ICs. The UCC27201 was still prone to failure during power-up, while the LM5106 was more stable. Stability improved after connecting an oscilloscope probe to the PWM signal / adding a 22pF capacitor, suggesting that PWM crosstalk may have been the cause. Analog sampling had measurement offsets. Several pins were missing pull-down resistors.

``V1.0`` Historical version, not open-sourced. Two-phase parallel architecture using the UCC27211 as the driver IC. It was extremely prone to failure during power-up. Analog sampling had measurement offsets.
``V0.3`` Not currently open-sourced. Uses a DrMOS architecture and is extremely compact (only 3*4cm). There is an issue with the control-signal voltage levels that still needs to be fixed.

``V0.2``Open-sourced separately on OSHWHUB, using the SC8802 as the main controller IC. Testing showed that it is prone to instability at high loop frequencies, so its use is not recommended.
``V0.1``Open-sourced separately on OSHWHUB, using a single-phase four-switch design. The analog circuitry, particularly the current sensing, has significant issues, so its use is not recommended.

## Firmware Build Environment

This project was developed and built using ``GCC 12.2.0``and``GNU make 4.4``, with ``Open On-Chip Debugger 0.12.0``used for flashing and debugging.

#### gnu Make Installation
Install GNU Make and add its path to PATH.

#### gcc-arm-none-eabi Installation

Install gcc-arm-none-eabi and add its path to PATH.

Note: If you are using the Windows installer, you can select “Add to path” on the installation completion screen to add it to the environment variables.


#### OPENOCD Installation


OPENOCD can be downloaded from [这个release页面](https://github.com/openocd-org/openocd/releases)下载。


1. Extract the downloaded OPENOCD archive and add the /bin directory inside the OPENOCD folder to PATH.
2. Create an environment variable named `OPENOCD_HOME`. Set its value to the path of the extracted OPENOCD folder.


#### Flashing the Program to the MCU

Modify these three lines in `flash.mk` to match your project name, debugger interface, and MCU model.
```makefile
...
PROJECT = YOUR PROJECT NAME.
TARGET = YOUR MCU. Example: stm32g4x
INTERFACE = YOUR DEBUGGER. Example: stlink-v2
...
```
TARGETmust match the filename of the compiled ELF file; otherwise, the file will not be found. This may already have been configured for you in this project. Then, you can do the following:

![图片](https://github.com/user-attachments/assets/12337571-52ef-417b-bfb9-2b61b50ccb31)

![图片](https://github.com/user-attachments/assets/9e7da938-75a6-4fb1-ac71-7e1215893b5a)



Of course, you can also enter `make` directly in the shell to compile, or use
```makefile
make -f flash.mk
```
to compile and flash the firmware to the MCU.

## Debugging


First, install the `cortex-debug` extension from the VS Code extension marketplace.

![图片](https://github.com/user-attachments/assets/678fb78e-b98d-450f-a36c-37499e926dc5)

Create a new `launch.json` file in the project's `.vscode` folder. Add the following content to the file:

```
{
    "version": "0.2.0",
    "configurations": [
        {
            "cwd": "${workspaceRoot}",
            "executable": "./build/{你的项目名称，例如supercapv4}.elf",
            "name": "Debug with OpenOCD",
            "request": "launch",
            "type": "cortex-debug",
            "servertype": "openocd",
            "configFiles": [
                "{OPENOCD文件夹}/share/openocd/scripts/interface/{你的调试器，如cmsis-dap}.cfg",
                "{OPENOCD文件夹}/share/openocd/scripts/target/{你的MCU，如stm32g4x}.cfg"
            ],
            "searchDir": [],
            "runToEntryPoint": "main",
            "showDevDebugOutput": "none"
        }
    ]
}
```

After flashing the firmware to the MCU, you can start debugging as follows:

![图片](https://github.com/user-attachments/assets/825daeaa-3938-48c7-8c08-9bbb622775e8)


## License

The project documentation is licensed under ``CC-BY-SA授权``, and the project itself is licensed under ``GPL3.0``. In short, you are free to use or modify this project, but you must provide attribution and release your modifications under the same license.

---

# [Robomaster 2024] Open Source Super Capacitor - Team [The Great Lakes/Pacific Spirit], UBC
In RoboMaster, supercapacitor modules are used to break through the base power limitations. By “filling in the valleys and shaving the peaks”, the capacitor modules use the surplus power to charge when the motor power is low and discharge when the motor power is high.

#### This project is an open source supercapacitor for Pacific Spirit/Great Lakes Union. You can access the detailed technical report and project description within the attached PDF document. Note: Currently, there's only a Chinese version available.
This supercapacitor controller is based on Four-Switch-Buck-Boost structure, with max power 1200w (20V/60A). Current response time < 200us. CAN bus protocal can be found at ``USER/Inc/cap_canmsg_protocal.h``.
#### You can find the PCB project at ``OSHWHUB.com``.[Link](https://oshwhub.com/ltyxh/psp-zhan-dui-duo-xiang-chao-dian)
#### You can find the demonstration video here [supercapcitor-Bilibili](https://www.bilibili.com/video/BV1VtHreHE9r)

The project has been tested on the robot.

The project documentation is licensed under ``CC-BY-SA`` and the project is licensed under ``GPL3.0``. In short, you are free to use or modify the project, provided you credit the source and open source it under the same license.


![oshw_cover](https://github.com/user-attachments/assets/11c34929-6fbd-4c02-ac69-c3f23819f20b)
