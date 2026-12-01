# ЛР3. REST API бронирования аудиторий

Django REST Framework, Djoser, PostgreSQL и модель данных ЛР2. Схема индивидуальной темы, набор CRUD и четыре агрегации подготовлены к согласованию. Методичка требует согласовать схему до выполнения предметной работы. Здесь сохранён проверяемый локальный проект для демонстрации предлагаемого варианта.

ЛР2 должна находиться рядом под именем `laboratory_work_2`. В ЛР3 есть отдельная конфигурация Django и маршруты API. Она подключает существующие модели, миграции, серверный сайт и настройки базы ЛР2.

## Запуск

Задайте PostgreSQL-переменные из [ЛР2](../laboratory_work_2/README.md). Из текущей папки выполните:

```powershell
uv venv --python 3.12 .venv
uv pip install --python .venv/Scripts/python.exe -r requirements.txt
$python = './.venv/Scripts/python.exe'
& $python manage.py migrate
& $python manage.py seed_rooms
& $python manage.py createsuperuser
& $python manage.py runserver 127.0.0.1:8000 --insecure
```

`/api/rooms/` и карточки каталога доступны без токена. Выдача токена и персональные запросы описаны в [отчёте MkDocs](docs/index.md).

## Проверка

```powershell
& $python -m mkdocs build --strict
pwsh -NoProfile -File ./verify-postgres.ps1
```

Сценарий использует существующий локальный образ Docker `postgres:17`, создаёт одноразовую базу и автоматически останавливает контейнер. Он проверяет миграции и тесты обеих лабораторных. С флагом `-Browser` запускается также сквозная проверка ЛР4 после установки зависимостей и сборки Vue.

Файлы практик и учебные ORM-запросы 3.1–3.2 лежат в [практиках](../../../practical_works/ganiev_artem/simple_django_web_project/README.md).
