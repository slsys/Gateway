# Контроллеры

## Настольные

<div class="controller-list">

<div class="controller-card">

[![Контроллер SLS Classic в круглом корпусе](./images/classic/catalog-clean.png) **SLS Classic**](./classic.md)

Контроллер с Zigbee и поддержкой SD-карт.

</div>

<div class="controller-card">

[![Круглая плата контроллера Modkam с Zigbee](./images/diy-modkam-edition/catalog-cutout.png) **DIY Modkam Edition**](./diy-modkam-edition.md)

Открытые проекты плат контроллеров с Zigbee для самостоятельной сборки.

</div>

<div class="controller-card">

[![SLS Hub с кнопкой Action](./images/hub/front.jpg) **SLS Hub**](./hub.md#hub-base)

Zigbee 3.0, Ethernet и беспроводные модули расширения.

</div>

<div class="controller-card">

[![SLS Hub Max с маркировкой над съёмным зелёным клеммником и на нём](./images/hub/hub-max-labeled.png) **SLS Hub Max**](./hub.md#hub-max)

Zigbee 3.0, Ethernet, 1-Wire и проводные модули расширения. Зелёный клеммник съёмный.

</div>

</div>

## На DIN рейку

<div class="controller-list">

<div class="controller-card">

[![SLS DIN Micro с маркировкой клемм](./images/din-micro/terminals.svg) **SLS DIN Micro**](./din-micro.md)

2 дискретных входа, 2 реле, Zigbee, 1-Wire и RS‑485.

</div>

<div class="controller-card">

[![SLS DIN Mini в чёрном корпусе, вид сверху](./images/din-mini/catalog-top.svg) **SLS DIN Mini**](./din-mini.md)

Слоты для радиомодуля Zigbee и проводного модуля с входами, выходами или шинами.

</div>

<div class="controller-card">

[![Чертёж лицевой панели SLS DIN IM](./images/din-im/din-im-front.png) **SLS DIN IM**](./din-im.md)

8 дискретных входов и 1-Wire.

</div>

<div class="controller-card">

[![Чертёж лицевой панели SLS DIN 4R](./images/din-4r/din-4r-front.png) **SLS DIN 4R**](./din-4r.md)

4 дискретных входа и 4 выхода в двух группах.

</div>

<div class="controller-card">

[![Чертёж лицевой панели SLS DIN 8R](./images/din-8r/din-8r-front.png) **SLS DIN 8R**](./din-8r.md)

8 дискретных входов, 8 выходов в четырёх группах и 1-Wire.

</div>

<div class="controller-card">

[![Чертёж лицевой панели SLS DIN PLC](./images/plc/plc-drawing.svg) **SLS DIN PLC**](./plc.md#plc-base)

8 дискретных входов, 6 модульных выходов и 1-Wire.

</div>

<div class="controller-card">

[![Чертёж лицевой панели SLS DIN PLC Max](./images/plc/plc-max-drawing.svg) **SLS DIN PLC Max**](./plc.md#plc-max)

8 дискретных входов, 4 аналоговых входа, 6 модульных выходов, 1-Wire и RS-485.

</div>

</div>

<style scoped>
.controller-list {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1rem;
  margin: 1rem 0;
}

.controller-card {
  padding: 0.75rem;
  border: 1px solid var(--vp-c-divider);
  border-radius: 0.65rem;
  background-color: var(--vp-c-bg-soft);
}

.controller-card:hover {
  border-color: var(--vp-c-brand-1);
}

.controller-card p {
  margin: 0.35rem 0 0;
  line-height: 1.5;
}

.controller-card p:first-child {
  margin-top: 0;
  font-size: 1.1rem;
}

.controller-card img {
  display: block;
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: contain;
  margin-bottom: 0.55rem;
  padding: 0.35rem;
  border-radius: 0.4rem;
  background-color: #fff;
}

@media (max-width: 560px) {
  .controller-list {
    grid-template-columns: 1fr;
  }
}
</style>
