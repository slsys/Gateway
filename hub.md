# SLS Hub и Hub Max

SLS Hub и Hub Max — настольные контроллеры автоматизации с Zigbee 3.0. Оба подключаются к локальной сети по Wi‑Fi или Ethernet. У Hub Max есть съёмный клеммник для питания, шин и проводного модуля расширения.

- [Сравнение моделей](#hub-specs)
- [Питание](#hub-power)
- [Расширение и индикация](#hub-expansion)
- [Видеообзоры](#hub-videos)
- [Аппаратные ревизии](#hub-revisions)

<a id="hub-specs"></a>

## Сравнение моделей

<table class="model-comparison">
  <thead>
    <tr>
      <th scope="col">Параметр</th>
      <th scope="col">SLS Hub</th>
      <th scope="col">Hub Max</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Zigbee</th>
      <td colspan="2">Координатор / Роутер</td>
    </tr>
    <tr>
      <th scope="row">Wi‑Fi</th>
      <td colspan="2">2,4 ГГц, IEEE 802.11 b/g/n</td>
    </tr>
    <tr>
      <th scope="row">Ethernet</th>
      <td colspan="2">10/100 Мбит/с</td>
    </tr>
    <tr>
      <th scope="row">Питание по USB</th>
      <td colspan="2">USB Type‑C</td>
    </tr>
    <tr>
      <th scope="row">Активный PoE</th>
      <td colspan="2">Опция IEEE 802.3af/at</td>
    </tr>
    <tr>
      <th scope="row">Пассивный PoE</th>
      <td>48 В</td>
      <td>12–48 В</td>
    </tr>
    <tr>
      <th scope="row">RTC/WDT</th>
      <td colspan="2">Опция, батарейка CR1225</td>
    </tr>
    <tr>
      <th scope="row">Внутренний ИБП (UPS)</th>
      <td colspan="2">Опция с литиевым аккумулятором</td>
    </tr>
    <tr>
      <th scope="row">Питание DC через клеммник</th>
      <td>—</td>
      <td>9–52 В DC</td>
    </tr>
    <tr>
      <th scope="row">1-Wire</th>
      <td>—</td>
      <td>1 шт., аппаратный мастер</td>
    </tr>
    <tr>
      <th scope="row">CAN 2.0</th>
      <td>—</td>
      <td>1 шт.</td>
    </tr>
    <tr>
      <th scope="row">Модули расширения</th>
      <td>Беспроводные</td>
      <td>Беспроводные и проводные</td>
    </tr>
  </tbody>
</table>

<div class="model-photos">
  <figure id="hub-base">
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/hub/front.jpg"><img src="./images/hub/front.jpg" alt="Корпус SLS Hub с круглой кнопкой Action"></a>
    <figcaption>SLS Hub</figcaption>
  </figure>
  <figure id="hub-max">
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/hub/hub-max-labeled.png"><img src="./images/hub/hub-max-labeled.png" alt="SLS Hub Max с маркировкой над съёмным зелёным клеммником и на нём"></a>
    <figcaption>SLS Hub Max, вид со стороны разъёмов. Зелёный клеммник съёмный.</figcaption>
  </figure>
</div>

<a id="hub-power"></a>

## Питание

Обе модели питаются через USB Type‑C.

С опциональным модулем активного PoE питание и данные передаются по кабелю Ethernet. Модуль поддерживается с ревизии `v1.2`. С этим модулем обе модели поддерживают пассивный PoE 48 В. SLS Hub Max также поддерживает пассивный PoE 12–48 В без модуля активного PoE.

В SLS Hub и Hub Max защитный менеджер питания автоматически выбирает источник питания, если одновременно подключено несколько источников.

Для питания SLS Hub Max через отдельный вход DC на клеммнике штатный диапазон составляет 12–48 В DC. Допустимый диапазон — 9–52 В DC.

<a id="hub-expansion"></a>

## Расширение и индикация

Обе модели поддерживают установку внутреннего ИБП (UPS) с литиевым аккумулятором и модуля RTC/WDT с батарейкой CR1225. ИБП поддерживает работу при отключении внешнего питания. RTC/WDT сохраняет ход часов и перезапускает контроллер при зависании. [Документация UPS](https://slsys.io/ups).

Обе модели оснащены программируемой кнопкой Action и RGB-подсветкой, которую можно использовать в сценариях. Кнопке Action можно назначить действие через подсистему IO. У SLS Hub Max 1-Wire и CAN выведены на съёмный клеммник. Проводные интерфейсы зависят от установленного модуля. [Подсистема IO](https://slsys.io/io) · [1-Wire](https://slsys.io/1wire) · [Подсветка](https://slsys.io/led_control) · [Первый запуск](https://slsys.io/firststart).

Для SLS Hub Max доступен модуль расширения RS‑485 с гальванической развязкой. При установленном модуле линия RS‑485 выведена на клеммы `A` и `B` группы `Module`. Интерфейс можно использовать для Modbus RTU и других сервисов SLS, работающих по RS‑485. [Modbus](https://slsys.io/modbus).

[![Маркировка клеммника SLS Hub Max. Module A и B, 1-Wire 5V, 1W и G, CAN L и H, DC Power G и V+.](./images/hub/hub-max-terminals.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/hub/hub-max-terminals.svg)

<a id="hub-videos"></a>

## Видеообзоры

[Обзор SLS Hub Max на канале «У Павла!»](https://www.youtube.com/watch?v=N4voiL9m050).

<a id="hub-revisions"></a>

## Аппаратные ревизии

| Ревизия | Описание |
| --- | --- |
| `v1.3` | Изменена схема тактирования Ethernet-контроллера. |
| `v1.2` | Добавлена поддержка активного PoE. |
| `v1.1` | Активный PoE не поддерживается. |
| `v1.0` | Активный PoE не поддерживается. |
