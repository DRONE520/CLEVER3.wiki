# Компоненты
* MCU - STM32F427VIT6 rev.3
* FRAM - FM25V02-G
* LDO Ультрамалошумящие LDO для датчиков и FMU
* MPU9250 , ICM20608, baro MS5611, магнит HMC5983
* Разъемы - GPS+I2C, RC-IN, PPM-IN, RSSI, SBus-IN, Spektrum-IN, USART3 ( TxD, RxD, CTS, RTS ), USART2 ( TxD, RxD, CTS, RTS) ), FRSky-IN, FRSky-OUT, CAN, USART8 (TxD, RxD), ESP8266 (полный набор), SERVO1-SERVO6, USART7 (TxD, RxD), JTAG (SWDIO, SWCLK), POWER-BRICK (VDD, Voltage, Current, GND), BUZZER-LED_BUTTON
* MicroSD card reader
* RGB LED
* Micro USB
* Устройство чтения карт MicroSD
* RGB LED
* Micro USB
* WiFi ESP8266 802.11bgn
* Разъёмы JST GH
[Подробнее](https://www.rcgroups.com/forums/showthread.php?2576614-Pixracer-Autopilot-the-new-PIXHAWK-generation-is-available)
# Характеристики
* Размеры - 36 x 36 мм, сетка с отверстиями 30,5 x 30,5 мм и отверстиями 3,2 мм
* Вес - (включая USB-накопитель и Wi-Fi) - 10,9 г, ACSP4 - 7,86 г, ACSP5 - 2,32 г
* Питание - 5-5.5В постоянного тока от разъема USB или PowerBrick
[Подробнее](https://www.rcgroups.com/forums/showthread.php?2576614-Pixracer-Autopilot-the-new-PIXHAWK-generation-is-available)
# Программное обеспечение
## Первоначальная установка и конфигурация
### Базовое оборудование
* Пульт дистанционного управления  
Taranis Plus (или аналогичный)
* Компьютер для разработки
MacBook Pro (начало 2015 г. и новее) с OSX 10.15 или новее  
Lenovo Thinkpad 450 (i5) с Ubuntu Linux 18.04 или более поздней версии  
* Наземный пункт управления (компьютер или планшет)
iPad (требуется адаптер телеметрии Wi-Fi)  
Любой ноутбук MacBook или Ubuntu Linux (может быть компьютером для разработки)  
Samsung Note 4 или аналогичный (любой последний планшет или телефон Android с достаточно большим экраном для эффективной работы QGroundControl )  
* Безопасные очки
* Tether (только для мультикоптеров — для более рискованных испытаний)
### Конфигурация
1. [Готовые решения](https://docs.px4.io/main/en/complete_vehicles/)
2. [Инструкция к сборке собственной конфигурации](https://docs.px4.io/main/en/airframes/)
## Создание программного обеспечения
_[Настройка среды разработки (Toolchain)](https://docs.px4.io/main/en/dev_setup/dev_env.html)_
### Загрузка исходного кода
Исходный код PX4 хранится на Github в [PX4/PX4-Autopilot](https://github.com/PX4/PX4-Autopilot) хранилище  
Чтобы получить самую последнюю («основную») версию на свой компьютер, введите в терминал следующую команду:
`git clone https://github.com/PX4/PX4-Autopilot.git --recursive`  
### Первая сборка (с использованием симулятора jMAVSim)
Сначала мы создадим смоделированную цель, используя консольную среду. Это позволяет нам проверить настройку системы, прежде чем переходить к реальному оборудованию и IDE  
Перейдите в каталог PX4-Autopilot и запустите [jMAVSim](https://docs.px4.io/main/en/simulation/jmavsim.html) используя следующую команду:  
`make px4_sitl jmavsim`  
* https://docs.px4.io/main/en/dev_setup/building_px4.html
* https://github.com/PX4/PX4-Autopilot
