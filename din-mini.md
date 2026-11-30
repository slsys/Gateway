# SLS DIN Mini

SLS DIN Mini — модульный контроллер автоматизации для монтажа на DIN-рейку. Он поддерживает один радиомодуль и один проводной модуль. Установленная плата определяет, какие входы, выходы и шины доступны на клеммах.

- [Характеристики и клеммы](#din-mini-specs)
- [Питание](#din-mini-power)
- [Модули расширения](#din-mini-modules)
- [Аппаратные ревизии](#din-mini-revisions)

<a id="din-mini-specs"></a>

## Характеристики и клеммы

| Параметр | SLS DIN Mini |
| --- | --- |
| Питание контроллера | 9–28 В DC |
| Локальная сеть | Wi‑Fi |
| Слот радиомодуля | 1 шт. |
| Слот проводного модуля | 1 шт. |
| Клеммы проводного модуля | 6 шт. |
| Карта памяти | SD |
| RTC | Опция, батарейка CR2032 |
| Размер корпуса | 2 DIN |

[![SLS DIN Mini в чёрном корпусе](./images/din-mini/catalog-render.png)](https://raw.githubusercontent.com/slsys/Gateway/master/images/din-mini/catalog-render.png)

<figure id="din-mini-terminals">
  <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/din-mini/catalog-top.svg"><img src="./images/din-mini/catalog-top.svg" width="240" alt="Вид SLS DIN Mini сверху с обозначениями клемм"></a>
  <figcaption>Схема клемм SLS DIN Mini</figcaption>
</figure>

Разъём питания съёмный. На контроллере есть программируемая кнопка и RGB-индикатор состояния. Кнопке можно назначить действие через подсистему IO. Радиомодуль Zigbee поддерживает подключение антенны через IPEX/U.FL. [Подсистема IO](https://slsys.io/io) · [Страница SLS DIN Mini в wiki SLS](https://slsys.io/devices/din_mini_base_rus) · [Подсветка](https://slsys.io/led_control).

<a id="din-mini-power"></a>

## Питание

Питание подают на отдельный съёмный клеммник. Штатный диапазон питания — 12–24 В DC. Допустимый диапазон — 9–28 В DC.

<a id="din-mini-modules"></a>

## Модули расширения

В wiki описаны радиомодули Zigbee на CC2538 с усилителем CC2592 и на CC2652P. Проводной модуль выбирают по нужным клеммам и интерфейсам.

| <span style="white-space: nowrap">Модуль</span> | Возможности |
| --- | --- |
| <span style="white-space: nowrap">Ввод-вывод</span> | 6 каналов для сухих контактов или транзисторных выходов. В wiki указана нагрузка до 0,5 А на выход и поддержка ШИМ. [Модуль IO](https://slsys.io/devices/din_mini_io_rus) |
| <span style="white-space: nowrap">1W-4IN</span> | 1-Wire и 4 дискретных входа для сухих контактов. [Шина 1-Wire](https://slsys.io/1wire) |
| <span style="white-space: nowrap">IO-COM</span> | RS‑485. В wiki также описана версия RS‑232. CAN и 1-Wire зависят от комплектации. [Модуль IO-COM](https://slsys.io/devices/din_mini_io_com_rus) |
| <span style="white-space: nowrap">Lighting</span> | DALI с питанием шины. В одной из комплектаций предусмотрены дискретные входы для сухих контактов, 3 шт. В wiki описана плата с двумя выходами 0–10 В и двумя 0–20 мА. [Модуль освещения](https://slsys.io/devices/din_mini_lighting_rus) |
| <span style="white-space: nowrap">Boiler</span> | OpenTherm для котла и внешнего термостата, а также 1-Wire. [Модуль отопления](https://slsys.io/devices/din_mini_boiler_rus) |
| <span style="white-space: nowrap">DoorPhone</span> | Подключение к линии координатного домофона и трубке. Дополнительно предусмотрены 2 входа для сухих контактов. [Модуль домофона](https://slsys.io/devices/din_mini_dp_rus) |

Назначение клемм зависит от установленного модуля. [Дискретные входы и выходы в IO](https://slsys.io/io) · [Modbus](https://slsys.io/modbus) · [OpenTherm](https://slsys.io/opentherm) · [Первый запуск](https://slsys.io/firststart).

<a id="din-mini-revisions"></a>

## Аппаратные ревизии

| Ревизия | Описание |
| --- | --- |
| `v1.2` | |
| `v1.1` | |
| `v1.0` | |
