# Quick Start

## 1. Установка

```bash
cd cerber
go build -o cerber .
```

Или в `~/go/bin`:

```bash
cd cerber
go build -o bin/cerber .
```

## 2. Базовые команды

```bash
cerber look example.ru
cerber find example.ru -w ./subdomains-500.txt
cerber find path example.ru -w ./hidden-path.txt -e 404
cerber google links example.ru --mode all
cerber api scan --spec ./openapi.json --host https://api.example.com --show 200
```

## 3. Проверка версии

```bash
cerber version
```
