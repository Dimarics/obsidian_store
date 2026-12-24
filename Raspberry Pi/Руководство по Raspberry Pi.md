## Содержание
- [Распиновка](<#Распиновка>)
- [Управление сетевым подключением](<#Управление сетевым подключением>)
- [Необходимые пакеты](<#Необходимые пакеты>)
- [Активация COM-порта](<#Активация COM-порта>)
- [Настройка камеры](<#Настройка камеры>)
- [Псевдоним устройства и правила для доступа](<#Псевдоним устройства и правила для доступа>)
- [Запуск точки доступа](<#Запуск точки доступа>)
- [Автозапуск программы](<#Автозапуск программы>)
- [Копирование системы](<#Копирование системы>)
- [Памятка по командам ROS 2](<#Памятка по командам ROS 2>)
- [Запуск последовательности ROS](<#Запуск последовательности ROS>)

## Распиновка

![[Распиновка GPIO Raspberry Pi.png|700]]
## Управление сетевым подключением

Список сетей:
```bash
nmcli connection show
```

Подключение к сети:
```bash
sudo nmcli connection up <имя сети>
```
```bash
sudo nmcli connection up netplan-wlan0-Bitrace49
```

## Необходимые пакеты

- libcamera-dev

## Активация COM-порта

sudo raspi-config -> interface options -> serial port -> no -> yes

| UART | Устройство | TX      | RX      |
| ---- | ---------- | ------- | ------- |
| 0    | ttyAMA0    | GPIO 14 | GPIO 15 |
| 1    | ttyAMA1    | GPIO 0  | GPIO 1  |
| 2    | ttyAMA2    | GPIO 4  | GPIO 5  |
| 3    | ttyAMA3    | GPIO 8  | GPIO 9  |
| 4    | ttyAMA4    | GPIO 12 | GPIO 13 |

## Настройка камеры

в файле /boot/firmware/config.txt

<!-- - закомментировать строчку camera_auto_detect

- добавить start_x=1 -->

## Псевдоним устройства и правила для доступа

1. Получить информациоб устройстве:
```bash
udevadm info --attribute-walk --name=/dev/video0 | grep -E "SUBSYSTEM|idVendor|idProduct|serial|index"
```

2. Создать правило:
```bash
sudo nano /etc/udev/rules.d/99-usb-tws-device.rules
```

3. Заполнить содержимым:
```txt
SUBSYSTEM=="video4linux", ATTRS{index}=="0", SYMLINK+="tws"
```
>Обязательно в одну строку!

4. Применение настроек:
```bash
sudo udevadm control --reload-rules
```
```bash
sudo udevadm trigger
```

## Запуск точки доступа

1. Помещаем файл Hotspot.nmconnection из репозитория в /etc/NetworkManager/system-connections:
```bash
sudo mv Hotspot.nmconnection /etc/NetworkManager/system-connections/
```

2. Применяем права:
```bash
sudo chown root:root /etc/NetworkManager/system-connections/Hotspot.nmconnection; sudo chmod 600 /etc/NetworkManager/system-connections/Hotspot.nmconnection
```

3. Перезагружаем NetworkManager
```bash
sudo systemctl restart NetworkManager
```
```bash
sudo nmcli connection reload
```

## Автозапуск программы

1. Поместить файл launch_server.service в /etc/systemd/system:
```bash
sudo mv launch_server.service /etc/systemd/system/
```

2. Активировать сервис:
```bash
sudo systemctl enable launch_server
```

## Копирование системы

<!-- 1) wget -O image-backup https://raw.githubusercontent.com/raspberrypi/documentation/develop/documentation/asciidoc/computers/os/scripts/image-backup

2) sudo chmod +x image-backup

3) копируем систему с помощью Win32 Disk Imager

4) Используя систему Linux сжимаем образ: sudo pishrink.sh phoenix.img phoenix_compact.img


sudo mount /dev/sda1 /mnt/flash

sudo dd if=/dev/mmcblk0 of=/mnt/flash/phoenix.img bs=4M status=progress conv=fsync

sudo dd if=/dev/sde of=/mnt/d/img/phoenix.img bs=4M status=progress conv=fsync -->

### Использование rpi-clone для копирования системы

#### Установка

Клонируем репозиторий:
```bash
git clone https://github.com/billw2/rpi-clone.git
```

Переходим в папку:
```bash
cd rpi-clone
```

Копируем скрипты в системную папку скриптов:
```bash
sudo cp rpi-clone* /usr/local/sbin/
```

***
#### Использование

Команда клонирования:
```bash
sudo rpi-clone sda -v
```

Проверка разделов:
```bash
blkid
```

Далее необходимо найти id загрузочного раздела на новой флешке с помощью команды blkid и указать его в /boot/cmdline.txt

или

в том же файле root=PARTUUID=... заменить на root=LABEL=rootfs

## Памятка по командам ROS 2

Загрузка окружения:
```bash
source ~/ros2_ws/install/setup.bash
```

Сборка с выбором пакета:
```bash
colcon build --packages-select <имя пакета>
```

Собрать всё:
```bash
colcon build --symlink-install
```

Запуск пакета:
```bash
ros2 run <имя пакета> <исполняемый файл>
```

Список топиков (-t с типом -v подробно):
```bash
ros2 topic list
```

Прочитать топик разово:
```bash
ros2 topic echo --once /имя_топика
```

Информация о топике:
```bash
ros2 topic info /имя_топика --verbose
```

Частота публикации топика:
```bash
ros2 topic hz /имя_топика
```

## Запуск последовательности ros

1. Загрузка окружения:
```bash
source ~/ros2_ws/install/setup.bash
```

2. Драйвер лидара:
```bash
ros2 launch ydlidar_ros2_driver x3_ydlidar_launch.py params_file:=/home/mes/ros2_ws/src/ydlidar_ros2_driver/params/ydlidar_x3.yaml
```

3. Публикатор статической трансформации:
```bash
ros2 run tf2_ros static_transform_publisher 0 0 0 0 0 0 base_link laser
```

4. Scan matcher:
```bash
ros2 run ros2_laser_scan_matcher laser_scan_matcher --ros-args -p publish_odom:=/odom -p publish_tf:=true
```

5. Slam toolbox:
```bash
ros2 launch slam_toolbox online_sync_launch.py slam_params_file:=/home/mes/ros2_ws/install/mahaon_ros2 share/mahaon_ros2/params/mapper_params.yaml
```

source ~/ros2_ws/install/setup.bash
ros2 launch mahaon_ros2 nav2_launch.py