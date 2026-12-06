# MetaBalbes

Макросы, горячие клавиши и сценарии для Windows. Здесь находятся исходники приложения, установщика и сервера маркета.

**[Скачать последнюю версию](https://github.com/DieRichX/MetaBalbes-Updates/releases/latest)** · [История обновлений](https://github.com/DieRichX/MetaBalbes-Updates/releases)

## Установка

Скачайте `MetaBalbes-Setup.exe` на странице выпуска. Для обновления выберите ту же папку, где уже установлена программа. Профили хранятся отдельно; удалять приложение перед обновлением не нужно.

## Что умеет приложение

- Папки макросов со своими клавишами, общие бинды и переключение наборов.
- Запись клавиатуры и мыши, редактор действий, повторы, условия и переменные.
- Колесо команд, текстовые триггеры, расписание и очередь выполнения.
- Оверлей с отдельной прозрачностью фона, свободным размещением и подсказками.
- Библиотека шаблонов, обмен файлами, история и восстановление.
- Маркет профилей: публикации, версии, обновления, отзывы и избранное.
- Четыре темы оформления и компактный редактор макроса.

Повторное нажатие клавиши макроса останавливает его. **Ctrl+F12** — аварийная остановка.

## Исходники и сборка

Полный проект опубликован в [MetaBalbes-Source-1.10.1.zip](https://github.com/DieRichX/MetaBalbes-Updates/releases/download/v1.10.1/MetaBalbes-Source-1.10.1.zip). Скачайте и распакуйте архив перед выполнением команд ниже.

Нужны Windows, .NET SDK 9 и .NET Framework 4.7.2 Developer Pack. Откройте PowerShell в папке репозитория:

```powershell
dotnet build legacy/MetaBalbes/MetaBalbes.csproj -c Release
dotnet build legacy/MetaBalbes.StudioChecks/MetaBalbes.StudioChecks.csproj -c Release
& legacy/MetaBalbes.StudioChecks/bin/Release/net472/MetaBalbes.StudioChecks.exe --compact
```

Приложение появится в `legacy/MetaBalbes/bin/Release/net472`. Зависимости загружаются из NuGet. Для сборки установщика:

```powershell
./scripts/build-installer.ps1
```

Пакет установщика создаётся из свежей сборки. Готовые бинарные файлы и личные профили в Git не хранятся.

## Структура

| Папка | Содержимое |
| --- | --- |
| `legacy/MetaBalbes` | C#-приложение: WinForms и WPF |
| `legacy/MetaBalbesSetup` | Установщик и откат обновлений |
| `legacy/MetaBalbes.StudioChecks` | Проверки интерфейса и логики |
| `market-server` | API маркета на Python |
| `scripts` | Сборка и подпись обновлений |

## Обновления

Официальное приложение получает сведения из `latest.json` и проверяет `latest.signed.json` перед установкой. Закрытый ключ подписи не входит в репозиторий. Для собственного распространения используйте свою пару ключей и измените адреса обновлений и маркета в исходниках.

## Лицензия

Код проекта опубликован под [MIT](LICENSE). Сторонние библиотеки распространяются на своих условиях — см. [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
