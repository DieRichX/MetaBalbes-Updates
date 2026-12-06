# Сторонние компоненты

Зависимости устанавливаются менеджерами пакетов и не перелицензируются этим проектом. Их уведомления и лицензии входят в соответствующие пакеты:

- Newtonsoft.Json 13.0.4 — https://www.nuget.org/packages/Newtonsoft.Json/13.0.4
- System.Resources.Extensions 9.0.0 — https://www.nuget.org/packages/System.Resources.Extensions/9.0.0
- .NET runtime — https://github.com/dotnet/runtime
- Flask, Pillow, gunicorn — версии указаны в `market-server/requirements.txt`.

В исходники не включены восстановленный загрузчик Costura и его встроенные бинарные файлы. Newtonsoft.Json подключается напрямую через NuGet.
