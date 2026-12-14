# Astra

```bash
astra-modeswitch list
astra-modeswitch <get|getname>
  # 0 - Орел (базовый)
  # 1 - Воронеж (усиленный)
  # 2 - Смоленск (максимальный)
```

## МКЦ

```bash
pdpl-user <username>
pdpl-user -i <level> <username>
```

## ЗПС - Замкнутая Программная Среда

Проверить состояние подсистемы:

```bash
astra-digsig-control status
```

Проверить подпись файла:

```bash
bsign -w /usr/bin/ls
```

### Самоподписание

```bash
# Создаем ключ
gpg --full-generate-key  # Алгоритм GOST_R34.10-2012 обязателен!
# Подписываем файл
bsign --sign --xattr kubectl
# Экспортируем публичный ключ в хранилище
gpg --export <key-id> | sudo tee /etc/digsig/xattr_keys/<key-id>
```

## Обновление

```bash
cat << EOF | sudo tee /etc/apt/sources.list
# Основной репозиторий
deb https://download.astralinux.ru/astra/stable/1.8_x86-64/main-repository/ 1.8_x86-64 main contrib non-free non-free-firmware

# Расширенный репозиторий
deb https://download.astralinux.ru/astra/stable/1.8_x86-64/extended-repository/ 1.8_x86-64 main contrib non-free non-free-firmware
EOF

cat << EOF | sudo tee /etc/apt/sources.list.d/astra-hotfix.list
# Hotfix-репозиторий, обновления (изменения) программного обеспечения основного репозитория
deb https://download.astralinux.ru/astra/stable/1.8_x86-64/hotfix-repository/ 1.8_x86-64-hotfix-main main contrib non-free non-free-firmware

# Hotfix-репозиторий, обновления (изменения) программного обеспечения расширенного репозитория
deb https://download.astralinux.ru/astra/stable/1.8_x86-64/hotfix-repository/ 1.8_x86-64-hotfix-extended  main contrib non-free non-free-firmware
EOF

sudo astra-update -A -r -T
sudo apt upgrade --enable-upgrade
```
