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
# Характеристики
* Размеры - 36 x 36 мм, сетка с отверстиями 30,5 x 30,5 мм и отверстиями 3,2 мм
* Вес - (включая USB-накопитель и Wi-Fi) - 10,9 г, ACSP4 - 7,86 г, ACSP5 - 2,32 г
* Питание - 5-5.5В постоянного тока от разъема USB или PowerBrick
### [Подробнее](https://www.rcgroups.com/forums/showthread.php?2576614-Pixracer-Autopilot-the-new-PIXHAWK-generation-is-available)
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
### Подключение к наземному управлению
Конфигурация PX4 по умолчанию требует подключения к наземному управлению перед взлетом.  
[Инструкция к скачиванию и настройке QGroundControl](https://docs.qgroundcontrol.com/master/en/getting_started/download_and_install.html)  
Дроном можно управлять, набрав:
`pxh> commander takeoff`  
PX4 можно использовать с рядом других [симуляторов](https://docs.px4.io/main/en/simulation/) , включая [Gazebo](https://docs.px4.io/main/en/sim_gazebo_gz/) , [Gazebo Classic](https://docs.px4.io/main/en/sim_gazebo_classic/) и [AirSim](https://docs.px4.io/main/en/simulation/airsim.html) .  
Все они запускаются с помощью make - например:  
`make px4_sitl gazebo-classic`
### Платы на базе NuttX/Pixhawk
Чтобы выполнить сборку плат на базе NuttX или Pixhawk, необходимо перейти в каталог PX4-Autopilot, затем вызвать make объект сборки для вашей платы.  
Например, для сборки оборудования [Pixhawk 4](https://docs.px4.io/main/en/flight_controller/pixhawk4.html) вы можете использовать следующую команду:  
`cd PX4-Autopilot
make px4_fmu-v5_default`  
В следующем списке показаны команды сборки для [стандартных](https://docs.px4.io/main/en/flight_controller/autopilot_pixhawk_standard.html) плат Pixhawk:
*[Holybro Pixhawk 6X (FMUv6X)](https://docs.px4.io/main/en/flight_controller/pixhawk6x.html): make px4_fmu-v6x_default
*[Holybro Pixhawk 6C (FMUv6C)](https://docs.px4.io/main/en/flight_controller/pixhawk6c.html): make px4_fmu-v6c_default
*[Holybro Pixhawk 6C Mini (FMUv6C)](https://docs.px4.io/main/en/flight_controller/pixhawk6c_mini.html): make px4_fmu-v6c_default
*[Holybro Pix32 v6 (FMUv6C)](https://docs.px4.io/main/en/flight_controller/holybro_pix32_v6.html): make px4_fmu-v6c_default
*[Holybro Pixhawk 5X (FMUv5X)](https://docs.px4.io/main/en/flight_controller/pixhawk5x.html): make px4_fmu-v5x_default
*[Pixhawk 4 (FMUv5)](https://docs.px4.io/main/en/flight_controller/pixhawk4.html): make px4_fmu-v5_default
*[Pixhawk 4 Mini (FMUv5)](https://docs.px4.io/main/en/flight_controller/pixhawk4_mini.html): make px4_fmu-v5_default
*[CUAV V5+ (FMUv5)](https://docs.px4.io/main/en/flight_controller/cuav_v5_plus.html): make px4_fmu-v5_default
*[CUAV V5 nano (FMUv5)](https://docs.px4.io/main/en/flight_controller/cuav_v5_nano.html): make px4_fmu-v5_default
*[Pixracer (FMUv4)](https://docs.px4.io/main/en/flight_controller/pixracer.html): make px4_fmu-v4_default
*[Pixhawk 3 Pro](https://docs.px4.io/main/en/flight_controller/pixhawk3_pro.html): make px4_fmu-v4pro_default
*[Pixhawk Mini](https://docs.px4.io/main/en/flight_controller/pixhawk_mini.html): make px4_fmu-v3_default
*[Pixhawk 2 (Cube Black) (FMUv3)](https://docs.px4.io/main/en/flight_controller/pixhawk-2.html): make px4_fmu-v3_default
*[mRo Pixhawk (FMUv3)](https://docs.px4.io/main/en/flight_controller/mro_pixhawk.html): make px4_fmu-v3_default (supports 2MB Flash)
*[Holybro pix32 (FMUv2)](https://docs.px4.io/main/en/flight_controller/holybro_pix32.html): make px4_fmu-v2_default
*[Pixfalcon (FMUv2)](https://docs.px4.io/main/en/flight_controller/pixfalcon.html): make px4_fmu-v2_default
*[Dropix (FMUv2)](https://docs.px4.io/main/en/flight_controller/dropix.html): make px4_fmu-v2_default
*[Pixhawk 1 (FMUv2)](https://docs.px4.io/main/en/flight_controller/pixhawk.html): make px4_fmu-v2_default
### Загрузка прошивки (прошивка платы)
Необходимо добавить upload к командам make, чтобы загрузить скомпилированный двоичный файл на оборудование автопилота через USB. Например:
`make px4_fmu-v4_default upload`  
Команды сборки для других плат приведены на [страницах контроллера полета для конкретной платы](https://docs.px4.io/main/en/flight_controller/) (обычно под заголовком «Сборка прошивки» ).  
Вы также можете перечислить все цели конфигурации с помощью команды:
`make list_config_targets`  
### Компиляция в графической IDE
[VSCode](https://docs.px4.io/main/en/dev_setup/vscode.html) — это официально поддерживаемая (и рекомендуемая) IDE для разработки PX4. Его легко настроить, и его можно использовать для компиляции PX4 как для моделирования, так и для аппаратной среды.  
### [Подробнее](https://docs.px4.io/main/en/dev_setup/building_px4.html)
# [Системная архитектура](https://docs.px4.io/main/en/concept/architecture.html)
# [Поддерживаемые симуляторы](https://docs.px4.io/main/en/simulation/)
## [Подробнее о создании ПО](https://docs.px4.io/main/en/dev_setup/building_px4.html)
## [Исходный код ](https://github.com/PX4/PX4-Autopilot)
