# Публикация сайта Sentra AI

Содержимое этой папки нужно разместить на `https://sentra-ai.app` с такими маршрутами:

- `privacy.html` должен быть доступен также как `/privacy`;
- `terms.html` — как `/terms`;
- `support.html` — как `/support`.

До отправки приложения проверьте HTTP 200, HTTPS-сертификат, мобильное отображение и работу `support@sentra-ai.app`. Если хостинг не поддерживает clean URLs, измените `ReleaseLinks` в приложении и URL в App Store Connect на адреса с `.html`.
