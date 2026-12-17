<div align="center">
  <img src="./media/floria.png" width="72" alt="">
  <h1>Floria Updates</h1>
  <p>Канал обновлений браузера Floria для Windows x64 и Linux x86_64</p>
  <p><a href="https://github.com/BellienSystem/Floria-Browser/releases/latest/download/FloriaSetup.exe"><strong>Скачать актуальную Floria</strong></a>　·　<a href="https://github.com/BellienSystem/Floria-Browser">Официальная страница</a>　·　<a href="https://github.com/BellienSystem/Floria-Browser/releases">Все выпуски</a></p>
</div>

## Linux x86_64

[Скачать архив](https://github.com/BellienSystem/Floria-Browser/releases/latest/download/Floria-Linux-x86_64.tar.xz) · [Подписанный манифест](./linux.json). При выходе новой версии браузер предложит открыть страницу выпуска. Распакуйте пакет и запустите `./install.sh` без sudo.

## Windows x64

**Floria 1.0 · сборка 3.** Если у вас предыдущая сборка 1.0, закройте браузер и запустите [установщик](https://github.com/BellienSystem/Floria-Browser/releases/latest/download/FloriaSetup.exe) в прежней папке установки. Проверка в настройках пропускает сборки с тем же номером версии.

**Floria 1.0 на Gecko.** Откройте настройки браузера, выберите «Обновления» и нажмите «Проверить обновления». Перед скачиванием можно прочитать описание выпуска.

**Floria 1.1 на WebView2 и более ранние версии.** Для перехода на Gecko один раз запустите [новый установщик](https://github.com/BellienSystem/Floria-Browser/releases/latest/download/FloriaSetup.exe). Старый профиль хранится отдельно. Ранее опубликованные файлы в корне этого репозитория оставлены для совместимости.

**Переход с Gecko 1.2.** В старой версии появится обновление с техническим номером 1.3. После установки браузер покажет 1.0 и продолжит получать обновления по новому каналу.

## Стабильный канал Gecko

| Файл | Назначение |
| --- | --- |
| [gecko.json](./gecko.json) | Переход со старой нумерации |
| [stable.json](./stable.json) | Версия, описание, контрольная сумма SHA-256 и подпись выпуска |
| [gecko/](./gecko/) | Установщики для обновления браузера |
| [update.json](./update.json) | Архивный канал WebView2 |

Браузер проверяет подпись манифеста и контрольную сумму скачанного установщика. Эта подпись относится к каналу обновлений. Установщик 1.0 не подписан сертификатом Windows.

[Сообщить о проблеме](https://github.com/BellienSystem/Floria-Browser/issues)


