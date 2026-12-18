# Сайт: code promo 1xBet Côte d'Ivoire

Статический сайт на французском, сборка не нужна. На хостинг загружается всё содержимое репозитория в корень домена.

- `index.html`: главная
- `application/index.html`: приложение (Android, iPhone)
- `inscription/index.html`: регистрация и проверка аккаунта
- `depot/index.html`: пополнение через Mobile Money
- `retrait/index.html`: вывод выигрыша
- `assets/`: картинки страниц и превью для соцсетей (`og-*.jpg`)
- `404.html`, `robots.txt`, `sitemap.xml`, `favicon.*`

## Заменить перед публикацией

| Заглушка | Что вписать | Где |
| --- | --- | --- |
| `VOTREDOMAINE.com` | домен без `https://` и `/` | все страницы, `robots.txt`, `sitemap.xml` |

Сверить условия бонуса с партнёрским кабинетом: они взяты со сторонних сайтов в декабре 2026.

## При изменениях

- Новая страница: добавить адрес в `sitemap.xml`, свои title, description, canonical и `og:*`.
- Правка текста: обновить `lastmod` в `sitemap.xml` и `dateModified` в JSON-LD. Вопросы FAQ в JSON-LD должны совпадать с текстом на странице.
- Смена промокода: он нарисован на картинках `code-promo-1xbet-smartphone.webp` и `og-code-promo-1xbet.jpg`, `inscription-1xbet-etapes.webp`, `og-inscription-1xbet.jpg`.
