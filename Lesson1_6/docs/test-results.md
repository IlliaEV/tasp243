# Результати тестування Cloud Operations Portal

Дата тестування: `2026-12-01` (регіон `us-east-1`).

| Тест | Передумова | Очікуваний результат | Фактичний результат |
|---|---|---|---|
| **Frontend** | S3 bucket створено, CloudFront заблоковано політикою Lab (`AccessDenied`) | Відкривається статична сторінка порталу | **Пройдено (через S3 Website Endpoint):** Запит до `http://cloud-portal-frontend-1796153952.s3-website-us-east-1.amazonaws.com` повернув HTML-сторінку `Cloud Operations Portal (Static Frontend)`. |
| **ALB** | Обидва EC2 (`web-a`, `web-b`) у стані `healthy` | HTTP-запит до DNS ALB отримує відповідь від бекенду | **Пройдено:** Запити на `http://cloud-portal-alb-39112239.us-east-1.elb.amazonaws.com` повертають HTTP 200 та сторінки `Backend Node A (us-east-1a)` і `Backend Node B (us-east-1b)`. |
| **Lambda** | Функція `cloud-portal-health-status` у стані `Active` | Виклик повертає JSON зі статусом `ok` | **Пройдено:** `aws lambda invoke` повернув `{"statusCode": 200, "body": "{\"status\": \"ok\", \"service\": \"cloud-operations-portal\", \"timestamp\": \"2026-12-01T19:54:38.301824Z\"}"}`. |
| **Відмова EC2** | Вузол `web-a` (`i-0deb21f7d4388f141`) зупинено через `stop-instances` | ALB виключає вузол і лишається доступним через `web-b` | **Пройдено:** Через 45 сек `i-0deb21f7d4388f141` отримав статус `unused`, `i-094644acdf341488a` лишився `healthy`, `curl` стабільно віддає `Backend Node B (us-east-1b)`. |
| **Cleanup** | Усі створені ресурси зафіксовані в `~/cloud-portal.env` | Платні ресурси видалені без залишків | **Виконується після демонстрації** за скриптом із `docs/cleanup-checklist.md`. |
