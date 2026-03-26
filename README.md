# Film Distribution Market analysis

## Introduction

**Client** - Ministry of Culture of the Russian Federation.

**Project Goal** - to analyze the Russian film distribution market and identify current trends. Particular attention is paid to films that received government support to determine the level of audience interest in such projects.

**Data Source** - the analysis utilizes data published on the Ministry of Culture's open data portal. The dataset includes information on distribution certificates, box office collections, and government funding, supplemented by data from KinoPoisk.

**Key Research Questions:**

- How many films were released each year? How has the distribution dynamic changed over time?
- In which years were total box office collections at their minimum and maximum?
- What are the mean and median box office collections for each year?
- Do age restrictions ("6+", "12+", "16+", "18+", etc.) affect box office performance during the 2015–2019 period?
- How much government funding is allocated to support Russian film distribution?
- Do government-funded films achieve a return on investment (pay off)?
- What are the ratings of government-funded films?

## Prerequisites

- Jupyter Notebook
- Python 3

## Data Description

- `title` - movie title
- `puNumber` - distribution certificate number,
- `show_start_date` - premiere date,
- `type` - movie type,
- `film_studio` - production studio,
- `production_country` - country of production,
- `director` - director,
- `producer` - producer,
- `age_restriction` - age category,
- `refundable_support` - refundable government support amount,
- `nonrefundable_support` - non-refundable government support amount,
- `financing_source` - source of government financing,
- `budget` - total movie budget,
- `ratings` - KinoPoisk rating,
- `genres` - movie genre,
- `box_office` - box office receipts (in rubles).

## Notes

`mkrf_movies.csv` and `mkrf_shows.csv` are private and cannot be shared. Example of data:

```csv
title,puNumber,show_start_date,type,film_studio,production_country,director,producer,age_restriction,refundable_support,nonrefundable_support,budget,financing_source,ratings,genres
Открытый простор,221048915,2015-11-27T12:00:00.000Z,Художественный,"Тачстоун Пикчерз, Кобальт Пикчерз, Бикон Пикчерз, Тиг Продакшнз",США,Кевин Костнер,"Дэвид Валдес, Кевин Костнер, Джейк Эбертс",«18+» - запрещено для детей,,,,,7.2,"боевик,драма,мелодрама"
Особо важное задание,111013716,2016-09-13T12:00:00.000Z,Художественный,"Киностудия ""Мосфильм""",СССР,Е.Матвеев,,«6+» - для детей старше 6 лет,,,,,6.6,"драма,военный"
Особо опасен,221038416,2016-10-10T12:00:00.000Z,Художественный,"Юниверсал Пикчерз, Кикстарт Продакшнз, Марк Платт Продакшнз, Рилейтивити Медиа, Спайгласс Интертейнмент, Стилкин Филмз, Топ Кау Продакшнз",США,Тимур Бекмамбетов,"Джим Лемли, Джейсон Нетер, Марк Е.Платт, Яйн Смит",«18+» - запрещено для детей,,,,,6.8,"фантастика,боевик,триллер"
Особо опасен,221026916,2016-06-10T12:00:00.000Z,Художественный,"Юниверсал Пикчерз, Кикстарт Продакшнз, Марк Платт Продакшнз, Рилейтивити Медиа, Спайгласс Интертейнмент, Стилкин Филмз, Топ Кау Продакшнз",США,Тимур Бекмамбетов,"Джим Лемли, Джейсон Нетер, Марк Е.Платт, Яйн Смит",«18+» - запрещено для детей,,,,,6.8,"фантастика,боевик,триллер"
```

```csv
puNumber,box_office
111000113,2450.0
111000115,61040.0
111000116,153030013.4
111000117,12260956.0
```
