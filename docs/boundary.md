# Boundary

## Users

Создание пользователя

```bash
# Создаем аккаунт
boundary accounts create password -name <account-name> -login-name <login> -password <password>

# Создаем пользователя boundary
boundary users create -scope-id <scope-id> -name <user-name> -description <user-description>

# Связываем пользвателя boundary с аккаунтом
# У одного пользователя иожет быть несколько способов авторизации (password + OIDC)
boundary users set-accounts -id <user-id> -account <account-id>
```

Аутентификация в клиенте

```bash
# export BOUNDARY_ADDR=http://127.0.0.1:9200
# export BOUNDARY_SCOPE_ID=
boundary authenticate [-addr=http://127.0.0.1:9200] [-scope-id o_cyjV0AWvv9]
```

## Targets

Каталог хостов (host-catalog) содержит все сервера, куда можно ходить через boundary. Для их добавления в таргеты (target) необходимо объединять их в наборы хостов (host-set).

Добавлять хосты из каталога напрямую нельзя, только через наборы.

```bash
# export BOUNDARY_SCOPE_ID=
# Создаем каталог хостов
boundary host-catalogs create static [-scope-id <project-id>] -name <catalog-name>
boundary host-catalogs list -scope-id <project-id>

# Создаем хосты
boundary hosts create static -name <host-name> -description <host-description> -host-catalog-id <catalog-id> -address <host-ip>
boundary hosts list -host-catalog-id <catalog-id>

# Создаем набор хостов
boundary host-sets create static -name <set-name> -description <set-description> -host-catalog-id <catalog-id>
boundary host-sets list -host-catalog-id <catalog-id>
boundary host-sets read -id <set-id>

# Добавляем хост в набор
boundary host-sets add-hosts -id <set-id> -host <host-id> -host <host-id>
```

## Connection

```bash
# Открываем TCP-прокси сессию
# export BOUNDARY_CONNECT_TARGET_SCOPE_ID=
boundary connect [-target-scope-id <project-id>] -target-id <target-id> -host-id <host-id>
boundary connect <alias>
```
