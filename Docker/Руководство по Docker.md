## Установка:

Linx:
```bash
curl -fsSL https://get.docker.com | sudo sh
```

Windows:

Скачиваем Docker Desktop

>В Windows для работы демона нужно запустить Docker Desktop

## Образ

Скачивание и сборка образа:
```bash
docker build -t <название образа> <путь>
```
>В качестве пути можно указать ссылку для загрузки исходников

Просмотр образов:
```bash
docker image ls
```
или
```bash
docker images
```

Удаление образа:
```bash
docker rmi <имя или ID образа>
```
>Предварительно нужно остановить все контейнеры, связанные с этим образом

Сохранение образа:
```bash
docker save -o <путь>/<имя_образа>.tar <имя_образа>:<тег>
```

Со сжатием:
```bash
docker save <имя образа>:<тег> | gzip > <путь>/<имя образа>.tar.gz
```

Загрузка образа:
```bash
docker load -i <имя образа>.tar.gz
```

## Контейнер

#### Запуск контейнера:
```bash
docker run <имя образа>
```

Флаги:
-d - (detached) флаг, возвращающий терминал
-it - войти в контейнер
--name <название контейнера>
--rm - автоматически удалить контейнер после его остановки
--net host - использовать сеть хоста
--device=/dev/<имя устройства> - доступ к устройству
--privileged - полный доступ к устройствам

##### Показать все контейнеры:
```bash
docker container ps -a
```
или
```bash
docker container ls -a
```

##### Логи запущенного контейнера:
```bash
docker logs <название контейнера>
```

##### Остановить контейнер:
```bash
docker stop <название контейнера>
```

##### Запуск остановленного контейнера:
```bash
docker start <название контейнера>
```

##### Удалить контейнер:
```bash
docker rm -f <название контейнера>
```

##### Подключиться к терминалу контейнера:
```bash
docker exec -it <название контейнера> bash
```
или
```bash
docker exec -it <название контейнера> sh
```

## Том

Флаг для создания с командой run
```bash
-v <название тома>:<путь>
```

Показать тома:
```bash
docker volume ls
```

Информация о томе:
```bash
docker volume inspect <название тома>
```

Удалить том:
```bash
docker volume rm <название тома>
```




сборка libcamera для Mahaon
### Что нужно скопировать в финальный образ

**Обязательно скопируйте:**

- Скомпилированные и установленные **библиотеки libcamera** (например, `libcamera.so`, `libcamera-base.so`)
    
- **Плагины GStreamer** (если вы включили `-Dgstreamer=enabled`), они находятся в `/opt/libcamera/build/src/gstreamer/`[](https://github.com/nautilus-unipd/raspberry-setup/blob/main/Dockerfile#1)
    
- **Модули IPA** (если они включены), они устанавливаются в системный каталог libcamera


**Не нужно копировать:**

 `meson`, `ninja`, `cmake`, `pkg-config` и другие инструменты сборки
  
- `libboost-dev`, `libgnutls28-dev`, `pybind11-dev` и другие `-dev` пакеты разработки
    
- Исходный код и промежуточные файлы в каталоге `build/`



```bash
sudo docker run \
	--name mahaon_ros2 \
	--privileged \
	--net host \
	--tmpfs /dev/shm:exec \
	-v /dev:/dev \
	-v /run/udev:/run/udev:ro \
	mahaon_ros2:v1.0 ros2 run mahaon_ros2 mahaon
```