# DevOps KR2 — вариант 2

Асаков Вячеслав, ЭФБО-08-24. Flask + Redis за Nginx.

Ресурс: https://notes.devops.local, внутренний порт 8002.
Ветка решения: kr2/variant-2; Pull Request не объединяется до защиты.
Исходный шаблон: коммит 3ee6c4b из https://github.com/NE4EL/devops-kr2.

Ревизия: docs/template-review.md; ответы к защите: docs/theory.md;
диагностика: docs/troubleshooting.md. Полные журналы и скриншоты хранятся
локально в evidence/ и приложены к Word-отчёту, а не публикуются.

На целевом учебном сервере создайте .env с новым REDIS_PASSWORD через
openssl rand -hex 24, установите chmod 600 .env и выполните
`docker compose up -d --build --wait`.
Действующий секрет не переносится на хост и не публикуется. Исходный пароль
шаблона в истории main считается раскрытым и в стенде не применяется.

Проверка клиента: `curl --cacert kr2.crt https://notes.devops.local/whoami`.
Сертификат публичный, закрытый ключ хранится только на сервере.
