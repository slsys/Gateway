# SLS DIN Micro

SLS DIN Micro — компактный свободно-программируемый контроллер формата 1 DIN. Базовая плата подключается по Wi‑Fi и CAN. В зависимости от комплектации доступны Zigbee, дискретные входы, релейные выходы и проводные интерфейсы.

- [Характеристики и клеммы](#din-micro-specs)
- [Входы и выходы](#din-micro-io)
- [Интерфейсы и опции](#din-micro-interfaces)
- [Аппаратные ревизии](#din-micro-revisions)

<a id="din-micro-specs"></a>

## Характеристики и клеммы

| Параметр | SLS DIN Micro |
| --- | --- |
| Питание контроллера | 12–48 В DC |
| Wi‑Fi | 2,4 ГГц |
| CAN | 1 шт. |
| Zigbee | Опция, координатор или роутер |
| Дискретные входы | 2 шт., опция |
| Релейные выходы | 2 шт., опция, до 5 А на реле |
| 1-Wire | 1 шт., опция |
| RS‑485 | 1 шт., опция |
| RTC/WDT | Опция, батарейка CR1225 |
| Размер корпуса | 1 DIN, ширина 17,5 мм |
| Гарантийный срок | 2 года |

<div class="model-photos terminal-views">
  <figure>
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/din-micro/terminals.svg"><img src="./images/din-micro/terminals.svg" alt="Клеммы SLS DIN Micro с опциями входов, реле, 1-Wire и RS-485"></a>
    <figcaption>Маркировка клемм</figcaption>
  </figure>
  <figure>
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/din-micro/product-photo.png"><img src="./images/din-micro/product-photo.png" alt="SLS DIN Micro в светлом корпусе"></a>
    <figcaption>SLS DIN Micro в светлом корпусе</figcaption>
  </figure>
</div>

| Маркировка | Назначение |
| --- | --- |
| `V+` и `G` | Питание постоянным током |
| `L` и `H` | Линии CAN |
| `1W` и `5V` | Данные и питание датчиков 1-Wire |
| `A` и `B` | Дифференциальная пара RS‑485 |
| `COM`, `iG`, `2`, `1` | Колодка дискретных входов |
| `C` и `NO` в группах `K1` и `K2` | Общий и нормально разомкнутый контакты соответствующего реле |

<a id="din-micro-io"></a>

## Входы и выходы

Опция дискретных входов позволяет подключать сухие контакты и детектировать напряжение. Входы гальванически развязаны. У каждого электромеханического реле свой сухой контакт `C`–`NO`. На панели находятся индикатор `Status` и сервисная кнопка `SW`. Кнопке можно назначить действие через подсистему IO. [Подсистема IO](https://slsys.io/io) · [Дискретные входы](https://slsys.io/io#io-di-types) · [Релейные выходы](https://slsys.io/io#io-relay).

<a id="din-micro-interfaces"></a>

## Интерфейсы и опции

RS‑485 и 1-Wire поставляются как одна опция. К 1-Wire подключают адресные цифровые датчики температуры, а RS‑485 можно использовать с Modbus RTU и другими сервисами. Для исполнения с Zigbee доступна внешняя антенна с разъёмом SMA. [1-Wire](https://slsys.io/1wire) · [Modbus](https://slsys.io/modbus) · [Анонс SLS DIN Micro](https://t.me/slssys/526).

<a id="din-micro-revisions"></a>

## Аппаратные ревизии

| Ревизия | Описание |
| --- | --- |
| `v1.0` | |
