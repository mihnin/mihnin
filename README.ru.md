[English](https://github.com/mihnin/mihnin#readme)　/　**Русский**　　　 [LinkedIn](https://www.linkedin.com/in/aleksei-mikhnin-49143825/)

![Алексей Михнин, архитектор ИИ-систем. Промышленный ИИ, SAP, 1С, Excel и прогнозирование.](https://raw.githubusercontent.com/mihnin/mihnin/master/portfolio-ru.svg?v=industrial-ai)

🎬 [**Знакомство за 30 секунд**](https://www.linkedin.com/feed/update/urn:li:activity:7540502867493711872/) · LinkedIn · English 0:00 / Русский 0:15

[**BaseModel · видео 1:45**](https://github.com/mihnin/BaseModel/releases/download/demo-v1/BaseModel-Brief-RU.mp4)　·　[**Проверить 12 прогнозов**](https://github.com/mihnin/mihnin/blob/master/working-capital.ru.md)　·　[**Как я выбираю архитектуру ИИ · EN**](https://www.linkedin.com/feed/update/urn:li:activity:7540469645993132032/)

Я **архитектор ИИ-систем**. Работаю с финансовыми и производственными подразделениями. Сопровождал 35 единиц отчётности в SAP и разработал платформу, которая связывает SAP, 1С и Excel внутри корпоративной сети.

Живу и работаю между **Москвой и Куала-Лумпуром**. Сейчас в Москве, открыт к удалённой работе.

## [BaseModel](https://github.com/mihnin/BaseModel/blob/main/README.ru.md)　·　Финансы и производство

**Когда казначейству стоит перепроверить прогноз?** Я проверил 60 прогнозов на месяц вперёд по пяти показателям на синтетических данных. По чистому оборотному капиталу годовая ошибка WAPE снизилась **с 8,17% до 6,56%**. При этом в пяти месяцах из двенадцати простой повтор прошлого месяца оказался точнее ансамбля.

[![Демонстрация BaseModel. Факт, прогноз ансамбля и значение прошлого месяца на синтетических данных.](https://raw.githubusercontent.com/mihnin/BaseModel/main/assets/cover-ru.png)](https://github.com/mihnin/BaseModel/blob/main/README.ru.md)

[**Сравните январь и июль**](https://github.com/mihnin/mihnin/blob/master/working-capital.ru.md). В январе ансамбль сократил ошибку почти вдвое. В июле он занизил прогноз сильнее, чем простой метод. В полном разборе показаны веса моделей, включая трансформер, и результаты по запасам, EBITDA, перевозкам и объёму производства. Отдельно описал, как применить этот подход к налоговому планированию и финансовой отчётности. Код приложения закрыт.

[**Разбор проекта**](https://github.com/mihnin/BaseModel/blob/main/README.ru.md)　·　[Видео · 2:42](https://github.com/mihnin/BaseModel/releases/download/demo-v1/BaseModel-RU.mp4)　·　[Архитектура](https://github.com/mihnin/BaseModel/blob/main/README.ru.md#архитектура)　·　[Галерея](https://github.com/mihnin/BaseModel/blob/main/GALLERY.ru.md)

## Как я выбираю архитектуру ИИ-системы

**Если изменится один факт, какие решения придётся пересмотреть?** Представим поставку на завод. Камера зафиксировала груз 31 декабря в 23:55. Кладовщик зарегистрировал поступление в SAP 1 января в 00:07.

- **На складе** агенты камер могут независимо следить за въездом и разгрузкой, считывать маркировку палет. Оркестратор сопоставляет время и идентификаторы событий с данными поставки. Если после разгрузки не хватает палеты, он сообщает об этом начальнику смены.
- **При закрытии года** один агент может сопоставить договор, документы приёмки и проводку SAP по единой версии данных. Сверки выполняет программа. Бухгалтер проверяет документы и утверждает корректировку.

<p align="center">
  <a href="https://github.com/mihnin/mihnin/blob/master/assets/agents-ru.png"><img src="https://raw.githubusercontent.com/mihnin/mihnin/master/assets/agents-ru.png" alt="Камера замечает груз 31 декабря в 23:55. Поступление вводят в SAP 1 января в 00:07. На производстве агенты камер сообщают оркестратору о въезде, разгрузке и маркировке. Для годового отчёта один агент проверяет договор, документы приёмки и проводки SAP, чтобы уточнить отчётный период." width="420"></a>
</p>

[**Полный разбор в LinkedIn на английском**](https://www.linkedin.com/feed/update/urn:li:activity:7540469645993132032/)

## Три моих мобильных приложения

Прежние облачные сервисы закрыты. Для каждого приложения есть разбор архитектуры, видео на русском и английском и интерактивный макет, который можно открыть без интернета.

| Проект | Как устроено приложение | Ссылки |
| :--- | :--- | :--- |
| [**PlateIQ**](https://github.com/mihnin/PlateIQ-AI/blob/main/README.ru.md) | По фото еды модель предлагает состав блюда. Пользователь уточняет вес порций и только потом сохраняет калории в дневник. | [Запуск](https://github.com/mihnin/PlateIQ-AI/blob/main/SETUP.ru.md) · [Видео](https://github.com/mihnin/PlateIQ-AI/releases/tag/guides-v1) |
| [**NODA**](https://github.com/mihnin/NODA-AI/blob/main/README.ru.md) | В расшифровке можно сразу поправить имена и сроки. По итоговому тексту NODA готовит протокол, список поручений и аудиообзор. | [Схема](https://github.com/mihnin/NODA-AI/blob/main/architecture/README.ru.md) · [Видео](https://github.com/mihnin/NODA-AI/releases/tag/guides-v1) |
| [**Stellara**](https://github.com/mihnin/Stellara-AI/blob/main/README.ru.md) | Отдельный модуль вычисляет положения планет. Модель пишет трактовку, а через MCP можно получить сами числовые данные. | [Схема](https://github.com/mihnin/Stellara-AI/blob/main/architecture/README.ru.md) · [Видео](https://github.com/mihnin/Stellara-AI/releases/tag/guides-v1) |

Для PlateIQ я открыл код Flutter и FastAPI, схему PostgreSQL и инструкцию по подключению своей модели. Для NODA и Stellara подготовил подробные разборы архитектуры. Дизайн интерфейсов всех трёх приложений — **MIKHEEVA NATALIIA**.

## Корпоративные проекты под NDA

Разрабатываю ботов, агентные системы и цифровые аватары. Внутри корпоративной сети запускаю модели с открытыми весами. Расчёты и проверку прав доступа выполняют отдельные инструменты. Многие проекты защищены соглашениями о конфиденциальности. По мере получения разрешений буду делиться отдельными примерами здесь и в LinkedIn.

Преподаю Python, аналитику больших данных и машинное обучение в Университете МИСИС.

[**Напишите мне в LinkedIn**](https://www.linkedin.com/in/aleksei-mikhnin-49143825/). Расскажите, какое решение хотите автоматизировать, от каких систем оно зависит и как вы проверяете результат. Внутренние данные компании не понадобятся.

[Мои книги](https://www.litres.ru/author/aleksey-mihnin/)　·　[Канал «AI in use»](https://t.me/ai_inuse)
