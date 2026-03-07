# Installation and Build

## Требования

- Go 1.22+
- Доступ к DNS/HTTP из среды запуска

## Сборка

```bash
cd cerber
go build -o cerber .
```

## Установка в PATH

```bash
cd cerber
go build -o bin/cerber .
```

Проверка:

```bash
which cerber
cerber version
```

## Локальные тесты

```bash
cd cerber
go test ./...
```
