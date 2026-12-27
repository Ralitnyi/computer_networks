# Домашнє завдання 3

## Завдання 1. Аналіз HTTP-заголовків та статус-кодів

Команда:
```bash
curl -I http://github.com
```

Результат:
```text
HTTP/1.1 301 Moved Permanently
Content-Length: 0
Location: https://github.com/
```

- **Статус-код:** `301 Moved Permanently` — означає постійний редирект на іншу адресу.
- **Location:** `https://github.com/` — сервер перенаправляє запит з HTTP на захищений HTTPS, щоб трафік йшов у зашифрованому вигляді.
- **Протокол:** `HTTP/1.1`

---

## Завдання 2. Робота з методами HTTP

Підняв простий локальний тестовий HTTP-сервер на Python (`127.0.0.1:8080`), який обробляє `POST` і повертає `201`, та виконав до нього запит:

```bash
curl -i -X POST -d "name=laptop&price=25000" http://127.0.0.1:8080/products
```

Результат:
```text
HTTP/1.0 201 Created
Server: BaseHTTP/0.6 Python/3.14.4
Date: Sun, 27 Dec 2026 12:52:18 GMT
Content-Type: application/json

{"status": "created", "data": "name=laptop&price=25000"}
```

- **Статус-код:** `201 Created` (ресурс успішно створено).
- **Чим `POST` відрізняється від `GET`:** у `GET` дані передаються прямо в URL (після `?`), такі запити можуть кешуватися браузером/проксі й лишаються в історії. У `POST` дані йдуть у тілі запиту (body), не світяться в адресному рядку, не мають жорсткого ліміту на довжину URL і за замовчуванням не кешуються.

---

## Завдання 3. Перевірка TLS-сертифіката

Команда:
```bash
openssl s_client -connect github.com:443
```

Ключові рядки з виводу:
```text
Certificate chain
 0 s:CN=github.com
   i:C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication CA DV E36
...
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
```

- **Issuer (хто видав сертифікат):** `C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication CA DV E36`
- **Протокол TLS:** `TLSv1.3`
- **Обраний шифр (Cipher Suite):** `TLS_AES_128_GCM_SHA256`

---

## Завдання 4. Аналіз безпеки Cookies

Команда:
```bash
curl -v https://github.com -o /dev/null
```

Заголовки `Set-Cookie` з відповіді:
```text
< set-cookie: _gh_sess=7PK4p4Dk3nXpqPMIT324lXwbf1%2BnO47LPXp91GG2W8BtCB0Nx50CaCMF%2BS0U%2BA%2FqXjsUEWlPG3O7YaxbWf4F1ZELYlhCnAG260nnKpp33H9tSLtZLZ26%2FTDVzfhllVYYG9ssTeTBEXsabI9BKD8%2FZZcST4kITSckuOaPFySSwwRldop1tJ0SqYjWz6Y%2FOO8FZ0WMhaZDgVOQWcbuZ1kMXDb23yYH18p0H9EBBlrXB%2BwvCtefVoHIxrql81PexyVsv105566H7FyERhdq9vVZpQ%3D%3D--JjXlbo7OC0jFtMfs--Ozgzu%2FRmMYkU%2BwG5G7709A%3D%3D; path=/; HttpOnly; secure; SameSite=Lax
< set-cookie: logged_in=no; expires=Mon, 27 Dec 2027 12:52:26 GMT; domain=.github.com; path=/; HttpOnly; secure; SameSite=Lax
```

- **Cookie ID:** `_gh_sess` (і також `logged_in`)
- **Атрибути:** `HttpOnly`, `Secure`, `SameSite=Lax`
- **Від якої атаки захищає `HttpOnly`:** від **XSS (Cross-Site Scripting)**. JavaScript у браузері не може прочитати таку куку через `document.cookie`, тому скрипт зловмисника не зможе вкрасти сесію.
- **Роль `Secure`:** браузер передаватиме цю куку виключно через зашифроване HTTPS-з’єднання і ніколи не відправить її по відкритому HTTP.

---

## Завдання 5. Архітектурне моделювання (Кейс)

- **Сценарій А (оновлення графіків цін у браузері в реальному часі): WebSocket.**
  Тримає постійне двостороннє з’єднання поверх одного TCP-каналу, тому сервер може миттєво пушити нові котирування без зайвих HTTP-заголовків і перепідключень, а клієнт — швидко перемикати підписки на тікери.
- **Сценарій Б (внутрішні мікросервіси білінг <-> облік): gRPC (поверх HTTP/2 + Protobuf).**
  Використовує компактний бінарний формат Protobuf замість текстового JSON і мультиплексування HTTP/2. Це дає мінімальну затримку, швидку серіалізацію та суворі типізовані контракти між сервісами.
