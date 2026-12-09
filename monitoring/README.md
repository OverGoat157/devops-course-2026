# Мониторинг VM

Развёртывание: скопируйте .env.example в .env, задайте пароль и выполните docker compose up -d.
Четыре HTTP-интерфейса привязаны к 127.0.0.1 VM. Используйте SSH-туннель.
В Grafana импортируйте dashboard.json; datasource UID — prometheus-lab.
Именованные тома сохраняют метрики и Grafana. docker compose down -v удаляет данные.
