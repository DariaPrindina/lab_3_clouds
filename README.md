# Лабораторная работа №3

Сервер: `104.238.27.72`  
Домены: `vibe-x.ru`, `dariaprindina.ru`

## 1 часть. Подтверждение выполненной настройки Nginx

### 1.1. Проверка состояния Nginx и валидности конфигурации

![Проверка nginx status и version](screenshots/image.png)
![Проверка nginx -t](screenshots/image-1.png)

### 1.2. Проверка виртуальных хостов и правил маршрутизации

![Проверка server_name и redirect для dariaprindina.ru](screenshots/image-3.png)
![Проверка server_name и redirect для vibe-x.ru](screenshots/image-4.png)

### 1.3. Подтверждение принудительного редиректа HTTP -> HTTPS

![Редирект для vibe-x.ru](screenshots/image-5.png)
![Редирект для dariaprindina.ru](screenshots/image-6.png)

### 1.4. Подтверждение доступности сайтов по HTTPS и TLS

![HTTPS + сертификат для vibe-x.ru](screenshots/image-7.png)
![HTTPS + сертификат для dariaprindina.ru](screenshots/image-8.png)
![Проверка certbot renew --dry-run](screenshots/image-9.png)

### 1.5. Проверка DNS-резолвинга доменов

![Проверка DNS](screenshots/image-10.png)

### 1.6. Проверка открытых портов web-сервера

![Проверка портов 80/443](screenshots/image-11.png)

### 1.7. Подтверждение обслуживания двух разных проектов

![Разный контент двух доменов](screenshots/image-12.png)

### 1.8. Подтверждение использования alias

![Фрагмент конфигурации с alias](screenshots/image-13.png)

### Вывод по 1 части

1. сервис `nginx` активен, конфигурация валидна
2. работает перенаправление `HTTP -> HTTPS`
3. оба домена доступны по HTTPS
4. для доменов настроены отдельные виртуальные хосты
5. сервер обслуживает два разных проекта на одном VPS
6. в конфигурации используется `alias`.

## 2 часть. Проверки уязвимостей

Проверки делала на собственных доменах

### 2.1. Path Traversal

В рамках проверки я выполнила попытки обращения к системным файлам через traversal-пути.

```bash
curl -i "https://vibe-x.ru/../../../../etc/passwd"
curl -i "https://vibe-x.ru/%2e%2e/%2e%2e/%2e%2e/%2e%2e/etc/passwd"
curl -i "https://dariaprindina.ru/../../../../etc/nginx/nginx.conf"
```

![Path traversal: попытка 1](screenshots/image-14.png)
![Path traversal: попытка 2](screenshots/image-15.png)
![Path traversal: попытка 3](screenshots/image-16.png)

По результатам ответов сервера доступ к системным файлам получен не был.

### 2.2. Перебор директорий и страниц через ffuf

Для проверки скрытых/служебных путей я выполнила перебор URL с помощью `ffuf` на обоих доменах.

```bash
ffuf -u https://vibe-x.ru/FUZZ -w <WORDLIST> -mc 200,204,301,302,307,401,403
ffuf -u https://dariaprindina.ru/FUZZ -w <WORDLIST> -mc 200,204,301,302,307,401,403
```

![ffuf: результаты для одного домена](screenshots/image-2.png)
![ffuf: результаты для второго домена](screenshots/image-17.png)

По итогам `ffuf` были получены ответы только в рамках доступных публичных маршрутов, критичных скрытых разделов выявлено не было.

### 2.3. Nikto (базовые misconfiguration)

Дополнительно я выполнила сканирование с помощью `nikto` для обоих доменов.

```bash
nikto -h https://vibe-x.ru
nikto -h https://dariaprindina.ru
```

![Nikto: результаты для vibe-x.ru](screenshots/image-19.png)
![Nikto: результаты для dariaprindina.ru](screenshots/image-20.png)

По результатам сканирования были получены предупреждения и диагностическая информация по конфигурации web-сервера.

### Вывод по 2 части

1. выполнена проверка `Path Traversal` для доменов `vibe-x.ru` и `dariaprindina.ru`
2. выполнен перебор директорий и страниц с помощью `ffuf` на обоих доменах
3. выполнено сканирование конфигурации web-сервера с помощью `Nikto`
4. попытки `Path Traversal` не дали доступа к системным файлам
5. по результатам `ffuf` критичных скрытых разделов не выявлено
6. `Nikto` показал диагностические замечания по конфигурации.
