# SLS DIN IM

SLS DIN IM — свободно-программируемый контроллер для сбора дискретных сигналов и измерения температуры. К нему подключают кнопки, герконы, датчики протечки и импульсные счётчики. Контроллер выполняет сценарии SLS Pro локально.

- [Характеристики и клеммы](#din-im-specs)
- [Питание](#din-im-power)
- [Дискретные входы](#din-im-inputs)
- [1-Wire](#din-im-1wire)
- [CAN](#din-im-can)
- [RTC/WDT](#din-im-rtc)
- [Аппаратные ревизии](#din-im-revisions)

<a id="din-im-specs"></a>

## Характеристики и клеммы

| Параметр | SLS DIN IM |
| --- | --- |
| Питание контроллера | 9–52 В DC |
| Дискретные входы | 8 шт. |
| 1-Wire | 1 шт. |
| CAN | 1 шт. |
| Wi-Fi | 2,4 ГГц, 802.11 b/g/n |
| RTC/WDT | Опция |
| Размер корпуса | 2 DIN, 36,6 × 90,2 × 57,5 мм |
| Температура воздуха при эксплуатации | От −40 до +80 °C |
| Относительная влажность | До 95 %, без конденсации влаги |
| Гарантийный срок | 2 года |
| Срок службы | 8 лет |

<div class="model-photos">
  <figure>
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/din-im/din-im-photo.jpg"><img src="./images/din-im/din-im-photo.jpg" alt="SLS DIN IM, вид спереди"></a>
    <figcaption>SLS DIN IM</figcaption>
  </figure>
  <figure>
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/din-im/din-im-front.png"><img src="./images/din-im/din-im-front.png" alt="Чертёж лицевой панели SLS DIN IM с маркировкой клемм"></a>
    <figcaption>Чертёж лицевой панели</figcaption>
  </figure>
</div>

Клеммники съёмные. На лицевой панели находятся индикаторы восьми дискретных входов, статусный RGB-индикатор `Status` и сервисная кнопка `SW`. После загрузки контроллера кнопке можно назначить действие через подсистему IO. [Подсистема IO](https://slsys.io/io).

| Надпись на корпусе | Назначение |
| --- | --- |
| `Digital inputs · 1…8` | Верхний ряд дискретных входов |
| `DC Power · V+ G` | Плюс и минус питания контроллера |
| `CAN · L H` | Дифференциальная пара CAN |
| `1-Wire · 5V 1W` | Питание датчиков и данные. Общий провод подключают к `G` колодки DC Power |
| `DI · iG COM` | `iG` для сухого контакта, `COM` для минуса источника сигнала |

<a id="din-im-power"></a>

## Питание

Номинальный диапазон питания — 12–48 В DC. Предельный диапазон питания — 9–52 В DC.

Плюс источника подключите к `V+`, минус — к `G` в группе **DC Power**. На схеме показан блок питания 24 В DC.

[![Блок питания 24 В DC подключён к клеммам V+ и G.](./images/din-im/dc-power.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/din-im/dc-power.svg)

<a id="din-im-inputs"></a>

## Дискретные входы

Клеммы `1`–`8` соответствуют каналам `DIN1`–`DIN8` в IO. Входы гальванически развязаны от цепи питания контроллера.

### Сухой контакт

Кнопку, выключатель или геркон подключите между выбранным входом и клеммой `iG`. На схеме используется вход `1`.

[![Сухой контакт кнопки подключён между входом 1 и клеммой iG SLS DIN IM.](./images/din-im/din-im-dry-contact.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/din-im/din-im-dry-contact.svg)

### Детекция напряжения

Для детекции постоянного напряжения до 24 В подключите плюс сигнала к выбранному входу, а минус источника сигнала — к `COM`.

[![Плюс источника 24 В DC подключён к входу 1, минус к COM на SLS DIN IM.](./images/din-im/din-im-voltage.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/din-im/din-im-voltage.svg)

[Дискретные входы в сервисе IO](https://slsys.io/io#io-di-types).

<a id="din-im-1wire"></a>

## 1-Wire

Шина 1-Wire позволяет подключать недорогие цифровые термодатчики, например DS18B20. У каждого датчика уникальный адрес, по которому контроллер различает устройства на одной шине.

При трёхпроводном подключении соедините `DQ` датчика с `1W`, `VDD` с `5V`, а `GND` с `G` в группе **DC Power**. При двухпроводном подключении соедините `VDD` с `GND` у датчика. К контроллеру идут `DQ` на `1W` и `GND` на `G`.

[![Трёхпроводное и двухпроводное подключение DS18B20 к SLS DIN IM. Общий провод подключён к G питания.](./images/din-im/din-im-one-wire.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/din-im/din-im-one-wire.svg)

[Шина 1-Wire в wiki SLS](https://slsys.io/1wire).

<a id="din-im-can"></a>

## CAN

Соедините `L` с линией CAN_L, `H` — с CAN_H. На обоих физических концах магистрали подключают по терминатору 120 Ом между `L` и `H`.

[![Пара CAN L и H соединяет контроллер и устройство CAN. На концах магистрали установлены терминаторы 120 Ом.](./images/din-im/can.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/din-im/can.svg)

<a id="din-im-rtc"></a>

## RTC/WDT

Опциональный модуль RTC/WDT сохраняет ход часов при отключении питания с помощью батарейки CR1225. Аппаратный сторожевой таймер перезапускает контроллер, если прошивка перестаёт обслуживать таймер.

<a id="din-im-revisions"></a>

## Аппаратные ревизии

| Ревизия | Описание |
| --- | --- |
| `v1.0` | |
