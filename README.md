# Qibla directions and Hijri month dates

Two small data files, free to use:

- [`data/qibla.csv`](data/qibla.csv): the Qibla direction for 774 cities, with coordinates and city names in English and Russian. Cities of Russia and Tajikistan also have Tajik names, cities of Russia and Uzbekistan also have Uzbek names.
- [`data/hijri-months.csv`](data/hijri-months.csv): the first day and the length of every month of the Umm al-Qura calendar, Hijri years 1446 to 1453 (July 2024 to April 2032).

They are the figures used on [1muslimapp.com](https://1muslimapp.com/en/) by the team of the 1Muslim app.

## Qibla directions

`qibla_deg` is the angle from true north, clockwise, along the shortest path to the Kaaba (21.42249, 39.82618), rounded to a whole degree. A phone compass shows magnetic north, so allow for the local difference.

| City | Qibla | Direction |
|---|---|---|
| Moscow | 176° | south |
| Kazan | 195° | south |
| Grozny | 194° | south |
| Tashkent | 240° | south-west |
| Dushanbe | 244° | south-west |
| Almaty | 247° | south-west |
| Istanbul | 152° | south-east |

The same calculation in Python:

```python
from math import atan2, cos, degrees, radians, sin, tan

def qibla(lat, lon, kaaba=(21.42249, 39.82618)):
    a, b, d = radians(lat), radians(kaaba[0]), radians(kaaba[1] - lon)
    return degrees(atan2(sin(d), cos(a) * tan(b) - sin(a) * cos(d))) % 360

round(qibla(55.7558, 37.6173))  # Moscow: 176
```

Columns: `id`, `country` (two-letter code of the list the city stands in on the site; `AB` is Abkhazia), `name_en`, `name_ru`, `name_tg`, `name_uz`, `lat`, `lon`, `qibla_deg`, `direction`, `page` (today's prayer times in that city).

## Hijri months

Columns: `hijri_year`, `month` (1 to 12), `name_en`, `starts` (Gregorian date), `days` (29 or 30).

The dates are calculated. A country may announce a month a day earlier or later after sighting the new moon, so check the local announcement for Ramadan and the two Eids.

## На русском

Направление киблы для 774 городов в градусах от севера по часовой стрелке и даты начала месяцев мусульманского календаря Умм аль-Кура на 1446–1453 годы хиджры. Данные можно свободно использовать с указанием источника. В вашей стране начало месяца могут объявить на день раньше или позже.

## Where the data is used

- Qibla by city: [English](https://1muslimapp.com/en/qibla/), [русский](https://1muslimapp.com/kibla/)
- Islamic calendar: [English](https://1muslimapp.com/en/islamic-calendar/), [русский](https://1muslimapp.com/musulmanskij-kalendar/)
- Prayer times by city: [English](https://1muslimapp.com/en/prayer-times/), [русский](https://1muslimapp.com/vremya-namaza/), [тоҷикӣ](https://1muslimapp.com/tg/vaqti-namoz/), [oʻzbekcha](https://1muslimapp.com/uz/namoz-vaqtlari/)

1Muslim is a free Muslim app for iPhone, iPad, Android and Huawei devices with prayer times, adhan, the Quran and a Qibla compass. This repository holds data only, not the app's source code.

## Mistakes

If a direction or a city name is wrong, open an issue or write to [support](https://support.1muslim.app/).

## License

[Creative Commons Attribution 4.0](LICENSE). Please credit "1Muslim" with a link to https://1muslimapp.com/.
