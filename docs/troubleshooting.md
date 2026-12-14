# Диагностика стенда перед защитой

1. Нет SSH: проверить VM, Host-only/NAT, правило 2222→2222, `sshd -t`, `ss -tlnp`, `ufw status`, `journalctl -u ssh`. Не закрывать исправную сессию до проверки новой.
2. HTTP не перенаправляет: проверить Host, активную ссылку, listen 80, `nginx -T`; применять `nginx -t && systemctl reload nginx`.
3. HTTPS: сначала `openssl x509 -noout -subject -issuer -dates -ext subjectAltName -in /etc/ssl/certs/kr2.crt`, затем `curl --cacert ...`. Не подменять проверку постоянным `-k`.
4. 403: проверить `namei -l /var/www/devops-site/index.html`, права файлов 644, каталогов 755, чтение от www-data; смотреть error.log.
5. 502: проверить `docker compose ps`, `curl 127.0.0.1:8002/health`, порт upstream и error.log; остановленный контейнер нужно запустить, а не перезагружать VM.
6. 500 при рабочем /health: исследовать БД/Redis, сеть backend, REDIS_HOST/DB_HOST, healthcheck, логи. Не выводить фактический пароль на экран.
7. Redis unhealthy: проверить `.env` на сервере и `REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli ping` внутри контейнера; пароль не передавать через `redis-cli -a` в видимых командах.
8. Открытый порт в обход Nginx: `docker compose port app 8002` должен вернуть только 127.0.0.1:8002. Исправить ports и пересоздать сервис; одного UFW недостаточно.
9. Потеря данных: проверить существование именованного тома. `down` его сохраняет, `down -v` удаляет; в КР2 `-v` не применять.
10. Закончить `scripts/audit.sh; echo $?`, проверить неизменность UFW, доступность обоих сайтов и права `.env` 600. Не публиковать секреты и закрытые ключи.
