Установка:
```bash
sudo apt install -y rsync inotify-tools
```

Копировать файл с прогрессом и информацией:
```shell
rsync -avP <путь>/<имя файла> <login>@<ip>:/<путь>/<имя файла>
```

Скрипт sync.sh:
```bash
#!/bin/sh
 
SRC="/path/"
DEST="login@ip:/path/"

# Функция синхронизации по контрольным суммам (-c) без переноса времени (нет -t)
do_sync() {
	rsync -rlvc --delete \
		--exclude='.git/' \
		--exclude='build/' \
		--exclude='*.tmp' \
		--exclude='CMakeLists.txt.user' \
		--exclude='sync.sh' \
		--exclude='sync.bat' \
		"$SRC" "$DEST"
}

get_local_state() {
    find "$SRC" \
		-not -path '*/.git/*' \
		-not -path '*/build/*' \
		-not -name '*.tmp' \
		-not -name 'CMakeLists.txt.user' \
		-not -name 'sync.sh' \
		-not -name 'sync.bat' \
		-type f -printf '%T@ %p\n' 2>/dev/null
}

echo "Первичная синхронизация..."
do_sync
LAST_STATE=$(get_local_state)

echo "Слежение за изменениями..."
while true; do
    sleep 0.5
    CURRENT_STATE=$(get_local_state)
    if [ "$CURRENT_STATE" != "$LAST_STATE" ]; then
        LAST_STATE="$CURRENT_STATE"
        do_sync
    fi
done
```

Установка прав:
```bash
chmod +x /path/sync.sh
```
chmod +x /mnt/d/Development/mahaon/mahaon_ros2/sync.sh

>Для входа без пароля настройте [SSH ключи](<SSH#Настройка ключей>)

***

При использовании в Windows в связке с WSL для быстрого доступа можно создать скрипт .bat:
```shell
@echo off
set "WIN_DIR=%~dp0"
wsl bash -c '"$(wslpath -u "%1")/sync.sh"' _ "%WIN_DIR:~0,-1%"
pause
```