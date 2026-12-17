<div align="center">
  <img src="./media/floria.png" width="72" alt="">
  <h1>Floria Updates</h1>
  <p>Канал обновлений браузера Floria для Windows x64</p>
  <p><a href="https://github.com/BellienSystem/Floria-Browser/releases/latest/download/FloriaSetup.exe"><strong>Скачать актуальную Floria</strong></a>　·　<a href="https://github.com/BellienSystem/Floria-Browser">Официальная страница</a>　·　<a href="https://github.com/BellienSystem/Floria-Browser/releases">Все выпуски</a></p>
</div>

## Получить обновление

**Floria 1.2 и новее.** Откройте настройки браузера, выберите «Обновления» и нажмите «Проверить обновления». Перед скачиванием можно прочитать описание выпуска.

**Floria 1.1 на WebView2 и более ранние версии.** Для перехода на Gecko один раз запустите [новый установщик](https://github.com/BellienSystem/Floria-Browser/releases/latest/download/FloriaSetup.exe). Старый профиль хранится отдельно. Ранее опубликованные файлы в корне этого репозитория оставлены для совместимости.

## Стабильный канал Gecko

| Файл | Назначение |
| --- | --- |
| [gecko.json](./gecko.json) | Версия, описание, контрольная сумма SHA-256 и подпись выпуска |
| [gecko/](./gecko/) | Установщики для обновления браузера |
| [update.json](./update.json) | Архивный канал WebView2 |

Браузер проверяет подпись манифеста и контрольную сумму скачанного установщика. Эта подпись относится к каналу обновлений. Установщик 1.2 не подписан сертификатом Windows.

[Сообщить о проблеме](https://github.com/BellienSystem/Floria-Browser/issues)


