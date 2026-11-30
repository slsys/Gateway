# SLS DIN PLC и DIN PLC Max

SLS DIN PLC и DIN PLC Max — универсальные свободно-программируемые контроллеры автоматизации. Они управляют освещением, отоплением, вентиляцией и другим оборудованием по сигналам проводных датчиков и выключателей. Оба контроллера устанавливаются на DIN-рейку и выполняют сценарии SLS Pro локально.

- [Сравнение моделей и клеммы](#plc-models)
- [Питание](#plc-start)
- [Дискретные входы](#plc-di)
- [Аналоговые входы SLS DIN PLC Max](#plc-ai)
- [1-Wire](#plc-1wire)
- [CAN](#plc-can)
- [RS-485 на SLS DIN PLC Max](#plc-rs485)
- [Модульные выходы](#plc-modules)
- [RTC/WDT](#plc-rtc-wdt)
- [Аппаратные ревизии](#plc-revisions)

<a id="plc-models"></a>

## Сравнение моделей и клеммы

SLS DIN PLC Max добавляет четыре аналоговых входа и порт RS-485. У обеих моделей слаботочные клеммы съёмные.

<table class="model-comparison">
  <thead>
    <tr>
      <th scope="col">Параметр</th>
      <th scope="col">SLS DIN PLC</th>
      <th scope="col">DIN PLC Max</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Питание контроллера</th>
      <td colspan="2">9–48 В DC</td>
    </tr>
    <tr>
      <th scope="row">Дискретные входы</th>
      <td colspan="2">8 шт.</td>
    </tr>
    <tr>
      <th scope="row">Модульные выходы</th>
      <td colspan="2">6 шт. контакты <code>NO</code> <code>C</code> <code>NC</code>.</td>
    </tr>
    <tr>
      <th scope="row">1-Wire</th>
      <td colspan="2">1 шт.</td>
    </tr>
    <tr>
      <th scope="row">CAN</th>
      <td colspan="2">1 шт.</td>
    </tr>
    <tr>
      <th scope="row">Wi-Fi</th>
      <td colspan="2">2,4 ГГц, 802.11 b/g/n</td>
    </tr>
    <tr>
      <th scope="row">RTC/WDT</th>
      <td colspan="2">Опция</td>
    </tr>
    <tr>
      <th scope="row">Аналоговые входы</th>
      <td>—</td>
      <td>4 шт.</td>
    </tr>
    <tr>
      <th scope="row">RS-485</th>
      <td>—</td>
      <td>1 шт.</td>
    </tr>
    <tr>
      <th scope="row">Размер корпуса</th>
      <td colspan="2">6 DIN, 106,25 × 90,2 × 57,5 мм</td>
    </tr>
    <tr>
      <th scope="row">Температура воздуха при эксплуатации</th>
      <td colspan="2">От −40 до +80 °C</td>
    </tr>
    <tr>
      <th scope="row">Относительная влажность</th>
      <td colspan="2">До 95 %, без конденсации влаги</td>
    </tr>
    <tr>
      <th scope="row">Гарантийный срок</th>
      <td colspan="2">2 года</td>
    </tr>
    <tr>
      <th scope="row">Срок службы</th>
      <td colspan="2">8 лет</td>
    </tr>
  </tbody>
</table>

1-Wire и CAN у обеих моделей, а также аналоговые входы и RS-485 у SLS DIN PLC Max не имеют гальванической развязки.

<div class="model-photos">
  <figure id="plc-base">
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/img/din6_plc_base.jpg"><img src="./img/din6_plc_base.jpg" alt="SLS DIN PLC с двумя группами дискретных входов"></a>
    <figcaption>SLS DIN PLC</figcaption>
  </figure>
  <figure id="plc-max">
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/plc-max-front.png"><img src="./images/plc/plc-max-front.png" alt="SLS DIN PLC Max с аналоговыми входами и RS-485"></a>
    <figcaption>SLS DIN PLC Max</figcaption>
  </figure>
</div>

### Чертежи контроллеров

<div class="diagram-grid">
  <figure>
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/plc-drawing.svg"><img src="./images/plc/plc-drawing.svg" alt="Векторный чертёж SLS DIN PLC, вид спереди. У входов 1–4 и 5–8 свои пары iG и COM" loading="lazy"></a>
    <figcaption>SLS DIN PLC</figcaption>
  </figure>
  <figure>
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/plc-max-drawing.svg"><img src="./images/plc/plc-max-drawing.svg" alt="Векторный чертёж SLS DIN PLC Max, вид спереди. У входов 1–8 общая пара iG и COM. Слева от них аналоговые входы и RS-485" loading="lazy"></a>
    <figcaption>SLS DIN PLC Max</figcaption>
  </figure>
</div>

На лицевой панели обеих моделей расположены шесть индикаторов состояния выходов `K1`–`K6`, статусный RGB-индикатор `Status` и сервисная кнопка `SW`. После загрузки контроллера кнопке можно назначить действие через подсистему IO. [Подсистема IO](https://slsys.io/io).

Клеммы показаны при взгляде спереди. Перед подключением сверьте маркировку на корпусе. [Сводная схема клемм](https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/terminals.svg).

| Надпись на корпусе | Назначение |
| --- | --- |
| `DC Power · V+ G` | Плюс и минус питания контроллера |
| `CAN · L H` | Два проводника шины CAN |
| `1-Wire · G 1W 5V` | Общий провод, данные и питание датчиков |
| `Analog inputs · 1 2 3 4 G` | Аналоговые каналы и их общий провод, только у Max |
| `RS-485 · A B` | Дифференциальная пара RS-485, только у Max |
| `Digital inputs · In1…In8` или `1…8` | Входы `DIN1`–`DIN8` в IO. Клеммы `iG` и `COM` находятся в этой же группе |
| `NO C NC` на выходе `K1`–`K6` | Контакты сменного релейного модуля. В IO этому каналу соответствует `OUT1`–`OUT6` |

<a id="plc-start"></a>

## Питание

Подключите плюс источника 9–48 В DC к `V+`, минус к `G` в группе **DC Power**. На схеме показан пример с блоком питания 24 В.

[![Блок питания 24 В DC и колодка DC Power. Плюс подключён к V+, минус к G.](./images/plc/power.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/power.svg)

<a id="plc-di"></a>

## Дискретные входы

К дискретным входам `DIN1`–`DIN8` подключают кнопки, выключатели, герконы, датчики с дискретным выходом и импульсные счётчики. Входы гальванически развязаны.

Обе схемы подходят для SLS DIN PLC и DIN PLC Max. На рисунках показана колодка **Digital inputs** DIN PLC Max. Первый вход подписан `1`, на базовом DIN PLC встречается маркировка `In1`. У DIN PLC пары `iG` и `COM` расположены отдельно для групп `1`–`4` и `5`–`8`. У DIN PLC Max одна пара на все входы.

### Сухой контакт

Подключите сухой контакт кнопки или геркона между входом `1` и клеммой `iG`. Подходят нормально разомкнутые (`NO`) и нормально замкнутые (`NC`) контакты.

[![Кнопка с сухим контактом подключена между входом 1 и iG на колодке дискретных входов SLS DIN PLC Max.](./images/plc/plc-max-dry-contact.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/plc-max-dry-contact.svg)

### Детекция напряжения

Подайте плюс сигнала постоянного тока на вход `1`, а минус источника сигнала подключите к `COM`. Для базового SLS DIN PLC указан предел 24 В DC. Питание самого контроллера подключается к `V+` и `G` по [схеме питания](#plc-start).

[![Плюс источника сигнала подключён к входу 1, минус к COM на колодке дискретных входов SLS DIN PLC Max.](./images/plc/plc-max-voltage-input.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/plc-max-voltage-input.svg)

[Дискретные входы в сервисе IO](https://slsys.io/io#io-di-types).

<a id="plc-ai"></a>

## Аналоговые входы SLS DIN PLC Max

На колодке **Analog inputs** контакты `1`–`4` соответствуют `AIN1`–`AIN4`. Клемма `G` служит общим проводом.

### Выбор режима аналогового входа

Перед снятием крышки обесточьте контроллер и цепи нагрузки. Над аналоговой колодкой находятся четыре трёхконтактных разъёма `AI1`–`AI4`. Джампер задаёт режим своего канала. Левый контакт на плате обозначен `I`, правый — `R`.

[![Расположение AI1–AI4 над колодкой AIN1–AIN4 и GND. Без джампера измеряется напряжение. I соединяет левый и средний контакты для измерения тока. R соединяет средний и правый для измерения сопротивления](./images/plc/plc-max-ai-jumpers.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/plc-max-ai-jumpers.svg)

| Положение джампера | Режим входа |
| --- | --- |
| Снят | Измерение напряжения до 10 В |
| Слева, `I` (левый и средний контакты) | Измерение тока до 20 мА |
| Справа, `R` (средний и правый контакты) | Измерение сопротивления, например при подключении термистора NTC |

### Датчики напряжения, тока и температуры

На схемах `G` означает общий контакт колодки **Analog inputs**. Сверьте обозначения выводов `U+`, `U−` и `S+` с паспортом датчика.

#### Датчик 0–10 В

Снимите джампер выбранного входа. Подключите сигнальный вывод `S+` трёхпроводного датчика к `AIN`, вывод `U+` к плюсу БП, а `U−` к минусу БП и клемме `G` аналоговой колодки.

[![Датчик 0–10 В. Сигнал S+ идёт на вход 1, U+ на плюс БП, U− на минус БП и клемму G.](./images/plc/analog-voltage.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/analog-voltage.svg)

#### Датчик 4–20 мА

Установите джампер выбранного входа в позицию `I`. Плюс БП подключите к `U+` датчика, `U−` датчика — к `AIN`. При выборе БП учитывайте минимальное напряжение датчика и падение напряжения на токовом входе и проводах.

При отдельном питании датчика минус его БП подключите к `G` колодки **Analog inputs**. При общем питании плюс БП подключите также к `V+` контроллера, а минус — к `G` колодки **DC Power**.

<div class="diagram-grid">
  <figure>
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/analog-current-separate-power.svg"><img src="./images/plc/analog-current-separate-power.svg" alt="Датчик 4–20 мА с отдельным БП. Плюс БП на U+ датчика, U− на вход 1, минус БП на G аналоговой колодки." loading="lazy"></a>
    <figcaption>Отдельный БП датчика</figcaption>
  </figure>
  <figure>
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/analog-current-shared-power.svg"><img src="./images/plc/analog-current-shared-power.svg" alt="Датчик 4–20 мА и контроллер от общего БП. Плюс БП на V+ контроллера и U+ датчика, U− датчика на вход 1, минус БП на G колодки DC Power." loading="lazy"></a>
    <figcaption>Общий БП датчика и контроллера</figcaption>
  </figure>
</div>

#### Термистор NTC

Установите джампер в позицию `R` и подключите два вывода термистора между выбранным `AIN` и клеммой `G`. Контроллер определяет температуру по сопротивлению. Для измерения температуры используйте NTC 10 кОм при 25 °C, B = 3950 К.

[![Термистор NTC подключён между входом 1 и G аналоговой колодки. Джампер установлен в позицию R.](./images/plc/analog-ntc.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/analog-ntc.svg)

[Аналоговые входы в сервисе IO](https://slsys.io/io#io-ai-types) · [Калибровка и пересчёт показаний](https://slsys.io/io#io-analog).

<a id="plc-buses"></a>

## Шины 1-Wire, CAN и RS-485

<a id="plc-1wire"></a>

### 1-Wire

Шина 1-Wire служит для подключения недорогих цифровых термодатчиков, например DS18B20. К одной линии данных можно подключить несколько датчиков. Контроллер различает их по уникальным заводским адресам.

Для трёхпроводного DS18B20 подключите `DQ` к `1W`, `VDD` к `5V`, `GND` к `G` в группе **1-Wire**. Несколько датчиков подключайте параллельно вдоль одной магистрали короткими ответвлениями. Для базового SLS DIN PLC заявлено до 20 устройств на шлейфе и защита выхода 5 В от перегрузки и короткого замыкания.


**Двухпроводное подключение с паразитным питанием.** Соедините `DQ` с `1W`, `GND` с `G`, а `VDD` замкните на `GND` у датчика. Клемма `5V` остаётся свободной. Для этой схемы мастер шины должен поддерживать паразитное питание.

[![DS18B20 на колодке 1-Wire SLS DIN PLC Max. Три провода: GND к G, DQ к 1W, VDD к 5V. Два провода: DQ к 1W, GND к G, VDD соединён с GND у датчика. Клемма 5V свободна.](./images/plc/one-wire.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/one-wire.svg)

[1-Wire в wiki SLS](https://slsys.io/1wire) · [Паспорт DS18B20](https://www.analog.com/media/en/technical-documentation/data-sheets/DS18B20.pdf).

<a id="plc-can"></a>

### CAN

Подключите `H` к `CAN_H`, `L` к `CAN_L`. Для линейной шины CAN HS нужны терминаторы 120 Ом на двух физических концах, включая встроенные, если они есть.

[![Колодка CAN SLS DIN PLC Max и устройство CAN. H соединяется с H, L с L. На концах магистрали показаны терминаторы 120 Ом между H и L.](./images/plc/can.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/can.svg)

[Поддержка SimpleCAN в SLS](https://t.me/s/slssys?after=497) · [Топология шины CAN HS](https://www.can-cia.org/can-knowledge/can-hs-transmission).

<a id="plc-rs485"></a>

### RS-485 на SLS DIN PLC Max

Клеммы `A` и `B` образуют пару RS-485. Порт доступен сервису Modbus RTU и другим сервисам контроллера. Используйте витую пару и сверяйте соответствие линий по паспорту подключаемого прибора. У разных приборов встречаются обозначения `A/B`, `D0/D1` и `+/−`. Для нескольких устройств проложите одну магистраль с короткими отводами. Схему сигнального общего провода уточните по документации подключаемого оборудования.

[![Колодка RS-485 SLS DIN PLC Max и устройство Modbus RTU. Клеммы A и B соединяют в соответствии с маркировкой подключаемого устройства.](./images/plc/rs-485.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/rs-485.svg)

#### Встроенный терминатор 120 Ом

Под крышкой над клеммами `A` и `B` расположен переключатель `SW1`. Сдвиньте его вправо, к отметке `ON`, чтобы подключить встроенный терминатор 120 Ом между линиями `A` и `B`.

[![Переключатель SW1 над клеммами A и B. Правое положение ON подключает терминатор 120 Ом между линиями A и B](./images/plc/plc-max-rs485-terminator.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/plc-max-rs485-terminator.svg)

У линейной магистрали по одному терминатору на каждом физическом конце. Если SLS DIN PLC Max стоит на конце линии, используйте его встроенный терминатор либо внешний резистор. На промежуточном устройстве оставляйте `SW1` выключенным.

[Подсистема Modbus](https://slsys.io/modbus) · [Руководство Modbus по последовательной линии](https://www.modbus.org/file/secure/modbusoverserial.pdf#page=27).

<a id="plc-modules"></a>

## Модульные выходы

У каждого контроллера шесть мест для выходных модулей. Выходам с маркировкой `K1`–`K6` на корпусе соответствуют каналы `OUT1`–`OUT6` в сервисе IO. Выбор модуля определяет, какую нагрузку можно подключить к соответствующему выходу. Перед заменой модуля обесточьте контроллер и подключённые цепи нагрузки.

<div class="model-photos">
  <figure>
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/plc-board.jpg"><img src="./images/plc/plc-board.jpg" alt="Открытый SLS DIN PLC с установленными модулями и свободным посадочным местом" loading="lazy"></a>
    <figcaption>Модули в разъёмах платы SLS DIN PLC</figcaption>
  </figure>
  <figure>
    <a href="https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/plc-output-modules.jpg"><img src="./images/plc/plc-output-modules.jpg" alt="Три платы сменных выходных модулей" loading="lazy"></a>
    <figcaption>Сменные выходные платы</figcaption>
  </figure>
</div>

| Модуль | Заявленные параметры | Применение |
| --- | --- | --- |
| Электромеханическое реле с переключающим контактом | 16 А, `NO/C/NC`, пусковой ток до 120 А | Коммутация нагрузки или управляющей цепи. Базовая комплектация по анонсам обеих моделей |
| Усиленное электромеханическое реле | 16 А, `NO`, пусковой ток до 500 А | Коммутация нагрузки с высоким пусковым током в пределах паспорта |
| Симисторное реле SSR | До 230 В AC, 2 А | Бесшумное включение и выключение совместимой нагрузки переменного тока |
| MOSFET для ШИМ | До 48 В DC, 5 А | Регулировка мощности совместимой нагрузки постоянного тока, например светодиодной ленты |
| ШИМ-модуль с перемычкой | До 5 В DC, 0,5 А | Низковольтная цепь, рассчитанная на ШИМ |

Пусковой ток реле относится к кратковременному импульсу и зависит от условий коммутации, указанных изготовителем.

### Подключение нагрузки к реле

`C` — общий контакт реле. При обесточенной катушке `C` замкнут с `NC`. При срабатывании реле `C` замыкается с `NO`. Для нагрузки, которая должна включаться при срабатывании, используйте `C` и `NO`.

На схеме лампа 230 В AC подключена через штатное электромеханическое реле. Фаза `L` проходит через `C` и `NO`, а нейтраль `N` идёт прямо к лампе.

[![Лампа 230 В AC подключена через реле K1. Фаза L идёт на C, NO соединён с фазным выводом лампы, нейтраль N идёт прямо к лампе.](./images/plc/relay.svg)](https://raw.githubusercontent.com/slsys/Gateway/master/images/plc/relay.svg)

[Релейные выходы в сервисе IO](https://slsys.io/io#io-relay) · [ШИМ-выходы в сервисе IO](https://slsys.io/io#io-pwm).

<a id="plc-rtc-wdt"></a>

## Часы реального времени и сторожевой таймер (RTC/WDT)

Опциональная плата RTC/WDT сохраняет показание часов при выключенном питании контроллера. Для часов используется батарейка CR1225. Аппаратный сторожевой таймер перезапускает контроллер, если прошивка перестаёт обслуживать таймер.

<a id="plc-revisions"></a>

## Аппаратные ревизии SLS DIN PLC Max

| Ревизия | Описание |
| --- | --- |
| `v1.2` | При расчёте напряжения прошивка учитывает делитель 1:2, при расчёте тока — шунт 250 Ом. |
| `v1.1` | При расчёте напряжения прошивка учитывает делитель 1:2, при расчёте тока — шунт 250 Ом. |
| `v1.0` | Для АЦП используется отдельная шина. При расчёте тока прошивка учитывает шунт 220 Ом. |

Перед подключением аналоговых датчиков и RS-485 к SLS DIN PLC Max `v1.0` сверьте схему платы этой ревизии.
