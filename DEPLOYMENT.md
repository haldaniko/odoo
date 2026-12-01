# Odoo для crm.panamerica.bg

Ветка `odoo-panamerica` основана на `odoo-hashtaghub`: это **Odoo 16.0**, как
и в проектных ветках `odoo-iot` и `odoo-plameli`, а не Odoo 19.0.
Дополнительные кнопки лицензии и проекта и их изображения удалены.
Docker-сборка и необязательный модуль AI Contact Import сохранены.
Образ использует Debian 12 Bookworm и Python 3.10; клиент PostgreSQL
устанавливается из репозиториев Bookworm. Настройки OpenRouter из `.env`
передаются контейнеру через Docker Compose.

## Docker на Linux-сервере

```bash
git clone --branch odoo-panamerica --single-branch https://github.com/haldaniko/odoo.git odoo-panamerica
cd odoo-panamerica
cp .env.sample .env
```

Заполните в `.env` два разных случайных пароля: `POSTGRES_PASSWORD` и
`ODOO_ADMIN_PASSWORD` (мастер-пароль управления базами Odoo). Например,
сгенерируйте каждый командой `openssl rand -hex 32`. Не коммитьте `.env`.
Поля OpenRouter нужны только для AI Contact Import.

Данные находятся в `/home/odoo-data/odoo-panamerica/`; путь можно изменить
через `ODOO_DATA_ROOT`. Каталог Odoo должен принадлежать пользователю контейнера:

```bash
docker compose -f docker-compose.prod.yml build
ODOO_UID=$(docker compose -f docker-compose.prod.yml run --rm --no-deps odoo id -u)
ODOO_GID=$(docker compose -f docker-compose.prod.yml run --rm --no-deps odoo id -g)
sudo mkdir -p /home/odoo-data/odoo-panamerica/odoo /home/odoo-data/odoo-panamerica/postgresql
sudo chown "$ODOO_UID:$ODOO_GID" /home/odoo-data/odoo-panamerica/odoo
docker compose -f docker-compose.prod.yml up -d
docker compose -f docker-compose.prod.yml logs --tail=100 odoo
curl -I http://127.0.0.1:8069/web/database/selector
```

Если меняли `ODOO_DATA_ROOT`, используйте этот путь и в `mkdir`/`chown`.
Основной HTTP-порт — `127.0.0.1:8069`, WebSocket — `127.0.0.1:8072`.
Nginx должен работать на том же сервере. PostgreSQL наружу не публикуется.
Не меняйте порты в `.env` без соответствующего изменения upstream в nginx.
Для production всегда указывайте `-f docker-compose.prod.yml`;
`docker-compose.yml` сохранён для разработки.

## Nginx и HTTPS

Готовый файл: [`docker/nginx/crm.panamerica.bg.conf`](docker/nginx/crm.panamerica.bg.conf).
Он перенаправляет HTTP на HTTPS и передаёт WebSocket на порт 8072.
DNS-записи домена должны указывать на сервер; порты 80 и 443 должны быть доступны.

Если сертификат ещё не выпущен, сначала установите временный HTTP-конфиг
(nginx и certbot должны быть установлены):

```bash
sudo mkdir -p /var/www/letsencrypt
sudo tee /etc/nginx/sites-available/crm.panamerica.bg >/dev/null <<'NGINX'
server {
    listen 80;
    listen [::]:80;
    server_name crm.panamerica.bg;
    location ^~ /.well-known/acme-challenge/ { root /var/www/letsencrypt; }
    location / { return 503; }
}
NGINX
sudo ln -sfn /etc/nginx/sites-available/crm.panamerica.bg /etc/nginx/sites-enabled/crm.panamerica.bg
sudo nginx -t && sudo systemctl reload nginx
sudo certbot certonly --webroot -w /var/www/letsencrypt -d crm.panamerica.bg
```

Когда сертификат есть, установите окончательный конфиг:

```bash
sudo cp docker/nginx/crm.panamerica.bg.conf /etc/nginx/sites-available/crm.panamerica.bg
sudo ln -sfn /etc/nginx/sites-available/crm.panamerica.bg /etc/nginx/sites-enabled/crm.panamerica.bg
sudo nginx -t && sudo systemctl reload nginx
sudo certbot renew --dry-run
```

Настройте перезагрузку nginx после продления сертификата:

```bash
sudo mkdir -p /etc/letsencrypt/renewal-hooks/deploy
printf '#!/bin/sh\nnginx -t && systemctl reload nginx\n' | sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx >/dev/null
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx
```

Откройте `https://crm.panamerica.bg`, создайте новую базу мастер-паролем из
`.env` и установите CRM и нужные приложения. Это отдельная установка;
существующие базы проектных веток не подключаются. Для обновлений используйте
`git pull` и `docker compose -f docker-compose.prod.yml up -d --build`.
