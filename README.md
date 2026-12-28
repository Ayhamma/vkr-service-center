# Проектный семинар и ВКР

Репозиторий для материалов проекта в седьмом и восьмом семестрах. Каждый этап сдаётся через pull request (PR). Исправления добавляются в тот же PR; после принятия работы преподавателем семинара его объединяют с `main`.

## Начать работу

1. Создайте репозиторий через **Use this template → Create a new repository**. Выберите **Public**, не включайте **Include all branches**. Для общего проекта достаточно одного репозитория команды.
2. Укажите тему и участников проекта внизу этой страницы.
3. В таблице курса каждый студент указывает свой GitHub username, репозиторий и ссылку на PR при сдаче этапа.
4. Прочитайте [порядок сдачи](course/submission.md) и [задания со сроками](course/assignments.md).

Условия лабораторных хранятся на Google Диске. На GitHub — шаблоны отчётов и пояснения, куда загрузить результаты:

- **ЛР 2:** [условия](https://docs.google.com/document/d/1AUkfCrnECeBZ_7J4OcKBxSRCcol2ODT-/edit) · [папка и сдача](course/lab2.md) · [шаблон `docs/research/report.md`](docs/research/report.md).
- **ЛР 3:** [условия](https://docs.google.com/document/d/1eUcNd1wMwoVaSu-DSS-cVRgLJvTT6vza/edit) · [папка и сдача](course/lab3.md) · [шаблон `docs/design/report.md`](docs/design/report.md).

## Обратная связь по курсу

Замечания, проблемы, предложения и идеи по проектному семинару можно оставить в [форме обратной связи](https://forms.yandex.ru/u/6ac504a2068ff07b7d5477dd/). ФИО указывать необязательно — отзыв можно отправить анонимно. [Подробнее о форме](course/feedback.md).

## Формат и структура

**Предпочтительный формат лабораторных — Markdown (`.md`).** DOCX и PDF также допускаются. Презентации — PPTX или PDF. Требования к оформлению итогового отчёта указаны в заданиях курса.

| Папка | Материалы |
|---|---|
| [docs/research/](docs/research/) | Тема, источники, аналоги, цель и задачи |
| [docs/requirements/](docs/requirements/) | Техническое задание и требования |
| [docs/design/](docs/design/) | Модели, диаграммы и архитектура |
| [docs/implementation/](docs/implementation/) | Реализация, запуск и проверка результата |
| [docs/results/](docs/results/) | Итоговый отчёт, материалы ВКР и выбранного варианта восьмого семестра |
| [assets/](assets/) | Изображения и диаграммы |
| [src/](src/) | Исходный код |

Инструкции находятся в `course/`, ваши документы — в `docs/`. Структуру можно менять под проект; папки по номерам лабораторных не нужны.

## Проект

**Тема:** Разработка клиент-серверной информационной системы автоматизации бизнес-процессов сервисного центра по ремонту цифровой техники.

**Участники:** Маатук Айхам ([@Ayhamma](https://github.com/Ayhamma)), группа K3421, ФПИн ИТМО.

**Проблема:** в сервисном центре приём и выдача ведутся в CRM HelloClient, а касса, зарплата и долги – в отдельной Google-таблице. Каждый ремонт вводится дважды, статус в CRM меняется только при приёме и выдаче, поэтому клиенты звонят 4–6 раз в день, а смена закрывается вручную по формулам.

**Решение:** надстройка над HelloClient через его REST API. Приём и выдача остаются в CRM; новая система добавляет Telegram-бота (уведомления клиентам, смена статуса инженером), заказ запчастей под ремонт, отчёт смены, расчёт зарплаты и долгов по правилам сервиса П1–П6.

**Ожидаемый результат:** сокращение звонков о статусе с 4–6 до 1–2 в день, отказ от двойного ввода, автоматическое закрытие смены; эффект подтверждается сравнением показателей до и после внедрения.

## Материалы

| Этап | Материал | PR |
|---|---|---|
| ЛР 2 – обоснование темы | [docs/research/report.md](https://github.com/Ayhamma/vkr-service-center/blob/s7-lab2/docs/research/report.md) | [#1](https://github.com/Ayhamma/vkr-service-center/pull/1) |
| ЛР 3 – проектирование | [docs/design/report.md](https://github.com/Ayhamma/vkr-service-center/blob/s7-lab3/docs/design/report.md) | [#2](https://github.com/Ayhamma/vkr-service-center/pull/2) |
| Итоговый отчёт 7 семестра | [PDF](docs/results/report.pdf) · [DOCX](docs/results/report.docx) | [#3](https://github.com/Ayhamma/vkr-service-center/pull/3) |
| Тезисы | [PDF](docs/results/thesis.pdf) | #3 |
| Презентация | [PDF](docs/results/presentation.pdf) | #3 |
| Диаграммы | [assets/diagrams/](assets/diagrams/) (BPMN 2.0 – файлы `.bpmn`, открываются в bpmn.io) | #3 |

Актуальные версии документов – в этом репозитории (ветка `s7-report`); копии на Google Диске обновляются из него.

## Стек (план реализации, 8 семестр)

Python (FastAPI), PostgreSQL, React, Telegram-бот (aiogram), интеграция с HelloClient Public API, Docker Compose.
