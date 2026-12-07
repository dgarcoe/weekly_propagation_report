# Propagación HF/VHF desde Vigo · semana 2026-W50

**EA1RKV · Unión de Radioaficionados de Vigo-Val Miñor** · estación de referencia
Vigo (IN52PE) · semana analizada: 30 de noviembre de 2026 – 6 de diciembre de 2026 ·
previsión: lun 7/12 – dom 13/12

> Este informe combina **lo que dice la teoría** (índices solares, predicciones) con **lo que pasó
> de verdad** (spots reales desde Galicia). Todas las horas en UTC salvo que se indique lo contrario.

## 1. El Sol y el campo geomagnético

- **Flujo solar (SFI):** media **121**, máximo 137, mínimo 102 ·
  tendencia frente a la semana anterior: **al alza (+31 %)** (media previa 92).
- **SSN efectivo aproximado:** ≈ **65** (SSN ≈ 1,14·SFI − 73,2) · número de manchas observado (media): 68.
- **Campo geomagnético:** 🟢 **tranquilo** · Kp máximo **3,33** · Ap medio **7** (máx. 12).
- **Fulguraciones:** 0 de clase X y 2 de clase M — la mayor, **M1.1** (mié 2/12 15:08 UTC). Una fulguración fuerte en el lado diurno puede provocar un *apagón de radio* (absorción en la capa D) durante minutos u horas.

| Día | SFI | Manchas | Ap | Kp máx. | |
|---|---:|---:|---:|---:|:-:|
| lun 30/11 | 102 | 59 | 5 | 2,00 | 🟢 |
| mar 1/12 | 108 | 57 | 3 | 1,67 | 🟢 |
| mié 2/12 | 114 | 80 | 5 | 2,00 | 🟢 |
| jue 3/12 | 127 | 70 | 5 | 2,33 | 🟢 |
| vie 4/12 | 122 | 72 | 12 | 3,33 | 🟢 |
| sáb 5/12 | 137 | 72 | 9 | 3,33 | 🟢 |
| dom 6/12 | 136 | 63 | 7 | 3,00 | 🟢 |

_Semáforo Kp: 🟢 ≤ 3 tranquilo · 🟡 4 inquieto · 🔴 ≥ 5 tormenta._

![La semana del Sol: rayos X, SFI y Kp](semana_solar.png)

_Cómo leerla, de arriba abajo. **Rayos X:** cada pico es una fulguración; si entra en la franja
rosa (clases M y X), en la cara iluminada de la Tierra la capa D absorbe la HF durante minutos u
horas (el famoso «apagón de radio»). Los huecos de la línea son cortes de datos: cerca de los
equinoccios el satélite pasa cada día un rato por la sombra de la Tierra. **SFI:** cuanto más alto, más arriba llega la MUF.
**Kp:** agitación del campo magnético cada 3 horas; las barras rojas son tormenta._

![Flujo solar de los últimos 12 meses y previsión](sfi_12meses.png)

_Estamos en la fase descendente del ciclo 25: el SFI baja poco a poco, con altibajos de ~27 días
(la rotación del Sol). La línea discontinua naranja marca la tendencia del último año; a la
derecha, en violeta, la previsión mensual de NOAA con su rango de incertidumbre (zona sombreada)._

### ¿Qué viene? Previsión de la actividad solar

**Próximos 3 días** (NOAA, la previsión más fiable; emitida el lun 7/12 12:30 UTC):

| Día | Kp máx. previsto | | Prob. apagón de radio R1–R2 | Prob. apagón fuerte (R3+) |
|---|---:|:-:|---:|---:|
| lun 7/12 | 3,00 | 🟢 | 15 % | 1 % |
| mar 8/12 | 2,67 | 🟢 | 15 % | 1 % |
| mié 9/12 | 3,67 | 🟢 | 15 % | 1 % |

_R1–R2 = fulguración M (apagón menor o moderado en la cara diurna); R3+ = fulguración X._

**Esta semana:** SFI entre 120 y 135, Ap máximo 12 y
Kp máximo 4 (🟡 inquieto); días con Kp ≥ 4 previstos:
mié 9/12, dom 13/12.

![Previsión de NOAA a 27 días](prevision_27dias.png)

**Hasta el sáb 2/1:** SFI entre 110 y 135; posible
agitación geomagnética (Kp ≥ 4) el mié 9/12, dom 13/12, vie 25/12, sáb 26/12.
_Esta previsión se basa en que el Sol gira sobre sí mismo cada ~27 días: las regiones activas y
los agujeros coronales que vimos hace una rotación suelen «volver a asomarse». Por eso acierta
bastante con las tendencias, pero no puede anticipar una fulguración concreta._

**A largo plazo:** NOAA prevé para mayo de 2027 un SFI medio mensual de
**116** (entre 103 y 127). Es decir, el ciclo 25 sigue
bajando: poco a poco, 10 m y 12 m abrirán menos días. De momento el Sol va según lo previsto: la media de los últimos 27 días
(111) está dentro del rango esperado para este mes.

## 2. Lo que pasó de verdad desde Galicia

Esta semana se registraron **361 243 spots**: 296 091 de WSPR con una
estación gallega en un extremo (7 estaciones en las cuadrículas IN52/IN53) y
65 152 de la Reverse Beacon Network en CW/RTTY con una estación del **distrito EA1** (el RBN
no da locator, así que no podemos separar Galicia de Asturias, Cantabria y Castilla y León).
Las bandas con más actividad fueron **40m** (119 720), **20m** (70 675), **80m** (53 244), **30m** (36 580), y la hora más movida, las **07 UTC**.

![Mapa de calor de spots por hora UTC y banda](heatmap_hora_banda.png)

_Cómo leerlo: cada casilla es una hora UTC en una banda; cuanto más oscura, más spots. Fíjate en
cómo las bandas altas (10–15 m) se «encienden» con el Sol y las bajas (40–80 m) de noche._

_La línea naranja es la **MUF(3000)F2 medida** por las ionosondas: por debajo de ella, la teoría dice
que la banda abre para un salto de 3 000 km. Si los spots siguen la línea, teoría y realidad coinciden._

### DX de la semana por banda

| Banda | Distancia | Estación gallega (WSPR) | Corresponsal | Locator | Continente | Cuándo | SNR |
|---|---:|---|---|---|---|---|---:|
| 160m | 5 280 km | EB1A | KH2R (oyó a Galicia) | FN21us | Norteamérica | lun 30/11 22:30 UTC | -26 dB |
| 80m | 18 000 km | EB1A | VK7JJ (oyó a Galicia) | QE38lr | Oceanía | lun 30/11 08:18 UTC | -26 dB |
| 60m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | lun 30/11 08:08 UTC | -29 dB |
| 40m | 19 869 km | EB1A | ZL3RCK (oyó a Galicia) | RE66ft | Oceanía | mar 1/12 05:24 UTC | -23 dB |
| 30m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | sáb 5/12 17:10 UTC | -26 dB |
| 20m | 19 828 km | EB1A | ZL3TKI (oyó a Galicia) | RE66hk | Oceanía | lun 30/11 10:20 UTC | -27 dB |
| 17m | 18 000 km | EB1A | VK7JJ (oyó a Galicia) | QE38lr | Oceanía | mar 1/12 14:28 UTC | -17 dB |
| 15m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | sáb 5/12 08:08 UTC | -19 dB |

_Distancias de círculo máximo medidas desde IN52PE (WSPR)._

### Rutas por continente

Spots de WSPR (Galicia) y RBN (distrito EA1) juntos, por continente del corresponsal:

| Continente | Spots | 160m | 80m | 60m | 40m | 30m | 20m | 17m | 15m | 12m | 10m | 
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Europa | **305 250** | 16244 | 48888 | 27458 | 104445 | 32974 | 55157 | 13468 | 6069 | 155 | 387 | 
| Norteamérica | **42 866** | 1063 | 3447 | 5808 | 12471 | 1748 | 11724 | 2145 | 3367 | 115 | 978 | 
| África | **7 455** | 578 | 856 | 800 | 1583 | 1022 | 1363 | 657 | 464 | 23 | 109 | 
| Oceanía | **3 488** | · | 13 | 80 | 666 | 706 | 1777 | 178 | 60 | 5 | 3 | 
| Asia | **1 432** | 5 | 40 | · | 360 | 79 | 473 | 56 | 340 | 27 | 52 | 
| Sudamérica | **709** | 1 | · | · | 191 | 18 | 181 | 55 | 185 | 10 | 68 | 
| Antártida | **43** | · | · | · | 4 | 33 | · | 6 | · | · | · | 

![Rutas desde Vigo por rumbo y distancia](rutas_continentes.png)

_Mapa centrado en Vigo: el ángulo es el rumbo al que apuntaría tu antena y la distancia al centro,
los kilómetros. Solo WSPR, porque el RBN no da locator: cada punto es un locator distinto
(1 435 en total) y la cifra entre paréntesis es cuántos hay de cada continente. Por eso no
coincide con los spots de la tabla, que suman todos los spots de WSPR y RBN._

### La ionosfera medida

Datos de las digisondas de **Roquetes (Ebro)** (40,8° N), **Dourbes** (50,1° N).
Solo usamos ionogramas con confianza de autoescalado ≥ 70 % y descartamos los valores
que se salen de lo que marcan sus vecinos (los errores típicos del escalado automático).

#### ¿Hubo esporádica E esta semana?

No: la foEs no pasó de 5,3 MHz en Roquetes (Ebro), 4,7 MHz en Dourbes.
Hace falta más de ~5,6 MHz para 10 m y más de ~10 MHz para 6 m. La esporádica E es sobre todo cosa de
mayo a agosto (y un repunte menor en diciembre).

#### Teoría frente a realidad

Comparamos, hora a hora, lo que dice la MUF(3000) medida con lo que se oyó de verdad a 2 000–4 000 km
(un salto de F2) en 20m, 17m, 15m. **Coinciden en el 88 %** de las
72 casillas hora × banda. En 1 la MUF decía «abierta» pero
no hubo spots (poca actividad WSPR en esa banda y hora, o absorción). En 8
hubo spots aunque la MUF típica no llegaba, sobre todo en 20m y 17m: días mejores
que la mediana o esporádica E. La línea naranja del mapa de calor muestra lo mismo de un vistazo.

#### Notas curiosas (Roquetes (Ebro))

- La capa F2 tuvo su pico a **226 km** de altura a mediodía y a 327 km de noche.
- La capa F1 apareció de día, con foF1 de hasta 5,3 MHz (14:15 UTC).
- **Spread-F:** se vio en 6 noche(s) (11 h en total). Son irregularidades de la capa F que en la radio se notan como *flutter* y ecos, sobre todo en 40–80 m de madrugada.

## 3. Previsión para la semana (lun 7/12 – dom 13/12)

### DX: fiabilidad prevista (VOACAP)

**En FT8** (el modo más usado, y el más parecido a los spots WSPR/RBN de la sección 2): bandas con
fiabilidad media ≥ 50 % por franja horaria (UTC), la mejor primero. En cursiva, la mejor banda
cuando ninguna llega al 50 % (apertura posible pero poco fiable):

| Destino | km | Rumbo | 00–04 | 04–08 | 08–12 | 12–16 | 16–20 | 20–24 | 
|---|---:|---:|---|---|---|---|---|---|
| Norteamérica este (Nueva York) | 5 307 | 291° | 80m, 40m, 30m | 40m, 80m, 30m | 40m, 30m, 80m | 20m, 17m, 15m | 20m, 17m, 30m | 40m, 30m, 80m | 
| Caribe (Santo Domingo) | 6 288 | 265° | 40m, 80m, 30m | 40m, 80m, 30m | 30m, 40m | 17m, 15m, 12m | 17m, 20m, 15m | 40m, 30m, 20m | 
| Sudamérica (Buenos Aires) | 9 922 | 219° | 20m, 30m, 17m | 30m, 40m | 17m, 20m, 15m | 15m, 12m | 12m, 15m, 10m | 17m, 20m, 15m | 
| Japón (Tokio) | 10 780 | 25° | _30m (37 %)_ | _30m (22 %)_ | _20m (41 %)_ | _30m (45 %)_ | 30m | 30m, 40m | 
| Oceanía (Sídney) | 18 035 | 69° | — | — | 12m, 10m | 12m, 10m, 15m | _20m (46 %)_ | — | 
| Sudáfrica (Johannesburgo) | 8 489 | 146° | 20m, 30m, 17m | _20m (36 %)_ | 12m, 15m | 12m, 10m, 15m | 15m, 12m, 17m | 20m, 17m, 30m | 

![Fiabilidad VOACAP por destino, banda y hora](voacap_fiabilidad.png)

**En CW** (a oído hace falta unos 14 dB más de señal que en FT8, así que se abren menos bandas):

| Destino | 00–04 | 04–08 | 08–12 | 12–16 | 16–20 | 20–24 | 
|---|---|---|---|---|---|---|
| Norteamérica este (Nueva York) | 40m, 80m, 30m | 40m, 80m | 40m, 30m | 20m, 15m, 17m | 20m, 17m, 30m | 40m, 30m | 
| Caribe (Santo Domingo) | 40m | 40m | 30m | 15m, 17m | 17m, 20m | 30m, 40m | 
| Sudamérica (Buenos Aires) | 20m | _30m (50 %)_ | _17m (45 %)_ | 15m | 12m, 10m | 17m, 15m | 
| Japón (Tokio) | — | — | — | — | _30m (39 %)_ | _30m (25 %)_ | 
| Oceanía (Sídney) | — | — | _10m (26 %)_ | _12m (36 %)_ | — | — | 
| Sudáfrica (Johannesburgo) | 20m | — | _12m (34 %)_ | 12m, 10m | 12m, 15m, 10m | 17m, 15m, 20m | 

_Supuestos: 100 W, dipolos de media onda a media longitud de onda de altura en los dos extremos,
ángulo de salida mínimo de 3° y ruido residencial. SSN usado: **73** (SSN efectivo del SFI previsto (129)).
En SSB hacen falta ~30 dB más que en FT8. VOACAP describe el promedio mensual: un día concreto puede
ir mucho mejor o peor._

### NVIS y contactos regionales (80 y 40 m)

Combinando Roquetes (Ebro), Dourbes y llevándolas a la latitud y la hora local de Vigo
(El Arenosillo sola, 5° más al sur, resulta algo optimista), la **foF2 mediana estimada en Vigo fue de
4,0 MHz** la
semana pasada: de 3,1 MHz de madrugada a 8,1 MHz hacia las
11 UTC. El pico de la
capa F2 estuvo de mediana a 261 km.

![foF2 por hora](fof2_arenosillo.png)

| Trayecto | sec φ | 80 m abierta | 40 m abierta | MUF (mín.–máx.) |
|---|---:|---|---|---|
| NVIS (Galicia, < 200 km) | 1,00 | 07–19 UTC | 11–13 UTC | 3,1–8,1 MHz |
| Vigo – Madrid (~460 km) | 1,32 | 00–22 UTC | 08–17 UTC | 3,9–11,5 MHz |
| Vigo – Barcelona (~900 km) | 1,91 | 20–10 UTC · _absorción: 10–20 UTC_ | 07–19 UTC | 5,3–17,2 MHz |

**A 3 000 km** (un salto de F2, p. ej. Canarias–Escandinavia): la **MUF(3000)F2 medida** fue de
9,3 a 28,9 MHz (máxima hacia las 11 UTC).
20m: 08–18 UTC · 17m: 08–18 UTC · 15m: 09–17 UTC · 12m: 10–13, 15–16 UTC · 10m: cerrada.

> **¿Por qué importa foF2?** Es la frecuencia más alta que la capa F2 devuelve a tierra cuando
> la señal sube en vertical. En NVIS (*Near Vertical Incidence Skywave*, antenas bajas que radian
> hacia arriba) solo rebotan las frecuencias **por debajo de foF2**: si foF2 cae por debajo de
> 7,1 MHz, los 40 m «saltan» Galicia y hay que bajar a 80 m. Para trayectos más largos la señal
> llega inclinada y la capa aguanta más: la MUF de un salto es aproximadamente
> **foF2 · sec(φ)**, donde φ es el ángulo de incidencia en la ionosfera, calculado con la altura
> real del pico (hmF2) que mide la ionosonda. Para 3 000 km usamos directamente la MUF(3000)F2 que
> publica la digisonda, que ya tiene en cuenta la curvatura de la Tierra.
>
> **¿Y por abajo?** La capa D absorbe las frecuencias bajas de día. La **fmin** (frecuencia más
> baja del ionograma) sube a mediodía por esa absorción: la usamos para estimar la LUF
> (≈ fmin · √sec φ en la capa D). Una banda está «abierta» si la MUF la supera con un 10 % de
> margen y la LUF queda por debajo; «absorción» son las horas en que la MUF la deja pasar pero la
> capa D la cierra.

### Línea gris

El jue 10/12, en Vigo amanece a las **07:52 UTC** y anochece a las **17:02 UTC**.
Durante el crepúsculo la absorción de la capa D desaparece antes de que se deshaga la capa F: es
el momento de buscar DX en 160, 80 y 40 m a lo largo del terminador.

| Destino | Orto DX | Ocaso DX | Terminador común (±45 min) | Noche en los dos extremos |
|---|---|---|---|---|
| Norteamérica este (Nueva York) | 12:09 | 21:28 | — | 21:28–07:52 |
| Caribe (Santo Domingo) | 11:01 | 22:03 | — | 22:03–07:52 |
| Sudamérica (Buenos Aires) | 08:33 | 22:59 | 07:48–08:37 UTC (orto Vigo / orto DX) | 22:58–07:52 |
| Japón (Tokio) | 21:39 | 07:27 | 07:07–08:12 UTC (orto Vigo / ocaso DX) | 17:02–21:40 |
| Oceanía (Sídney) | 18:37 | 08:58 | 08:13–08:37 UTC (orto Vigo / ocaso DX) | 17:02–18:37 |
| Sudáfrica (Johannesburgo) | 03:08 | 16:52 | 16:17–17:37 UTC (ocaso Vigo / ocaso DX) | 17:02–03:08 |

_El «terminador común» es la línea gris propiamente dicha (amanecer o anochecer a la vez en los dos
extremos). La «noche en los dos extremos» es la ventana para 160 y 80 m, y a menudo para 40 m._

## 4. Agenda y efemérides

### Concursos del fin de semana

| Concurso | Empieza (UTC) | Termina (UTC) | Horas |
|---|---|---|---:|
| [K1USN Slow Speed Test](https://www.contestcalendar.com/weeklycontdetails.php?ref=003hdwix) | vie 11/12 20:00 | vie 11/12 21:00 | 1 |
| [ARRL 10-Meter Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h4w2v) | sáb 12/12 00:00 | lun 14/12 00:00 | 48 |
| [PODXS 070 Club Triple Play Low Band Sprint](https://www.contestcalendar.com/weeklycontdetails.php?ref=003geyri) | sáb 12/12 00:00 | lun 14/12 23:59 | 72 |
| [TRC Digi Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h7wfx) | sáb 12/12 06:00 | dom 13/12 18:00 | 36 |
| [SKCC Weekend Sprintathon](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h2bnw) | sáb 12/12 12:00 | lun 14/12 00:00 | 36 |
| [ARI 40/80 Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h4oqm) | sáb 12/12 13:00 | dom 13/12 12:59 | 24 |
| [International Naval Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h6e3k) | sáb 12/12 16:00 | dom 13/12 15:59 | 24 |
| [QRP ARCI Holiday Homebrew Sprint](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h8bja) | dom 13/12 20:00 | dom 13/12 23:00 | 3 |

### Lluvias de meteoros (meteor scatter en 6 m y 2 m)

- **Gemínidas** — máximo lun 14/12 (dentro de 7 días), THZ ≈ 150 · la más intensa del año · _activa esta semana_.
- **Úrsidas** — máximo mar 22/12 (dentro de 15 días), THZ ≈ 10.
- **Cuadrántidas** — máximo dom 3/1 (dentro de 27 días), THZ ≈ 110 · máximo corto (~6 h).

_Consejo: el meteor scatter funciona mejor al amanecer local, cuando la Tierra «barre» los
meteoros de frente. Modos: MSK144 (6 m/2 m) con WSJT-X._

### Pases de satélites desde Vigo

Los mejores pases (elevación máxima ≥ 30°) de cada satélite:

| Satélite | Día | AOS (UTC) | LOS (UTC) | Hora local | Elev. máx. | Min |
|---|---|---|---|---|---:|---:|
| FO-29 | lun 7/12 | 05:52 | 06:08 | 06:52 | 83° | 16 |
| AO-7 | lun 7/12 | 18:30 | 18:52 | 19:30 | 81° | 22 |
| FO-29 | lun 7/12 | 18:44 | 19:04 | 19:44 | 75° | 20 |
| RS-44 | lun 7/12 | 21:35 | 21:55 | 22:35 | 76° | 20 |
| AO-123 | lun 7/12 | 21:39 | 21:49 | 22:39 | 74° | 11 |
| ISS | mar 8/12 | 08:44 | 08:55 | 09:44 | 73° | 11 |
| SO-50 | mar 8/12 | 17:20 | 17:34 | 18:20 | 67° | 14 |
| FO-29 | mié 9/12 | 05:47 | 06:03 | 06:47 | 76° | 16 |
| RS-44 | mié 9/12 | 10:38 | 10:58 | 11:38 | 83° | 21 |
| AO-27 | mié 9/12 | 10:59 | 11:14 | 11:59 | 75° | 15 |
| ISS | mié 9/12 | 14:25 | 14:36 | 15:25 | 83° | 11 |
| AO-7 | mié 9/12 | 18:22 | 18:45 | 19:22 | 88° | 22 |
| SO-50 | vie 11/12 | 16:31 | 16:45 | 17:31 | 67° | 14 |
| AO-7 | vie 11/12 | 18:15 | 18:38 | 19:15 | 85° | 22 |
| RS-44 | vie 11/12 | 21:17 | 21:37 | 22:17 | 85° | 20 |
| AO-123 | sáb 12/12 | 08:58 | 09:08 | 09:58 | 75° | 11 |
| AO-27 | sáb 12/12 | 11:08 | 11:24 | 12:08 | 90° | 15 |
| AO-123 | sáb 12/12 | 21:51 | 22:02 | 22:51 | 72° | 11 |
| SO-50 | dom 13/12 | 01:17 | 01:30 | 02:17 | 64° | 13 |
| ISS | dom 13/12 | 12:49 | 13:00 | 13:49 | 88° | 11 |
| AO-27 | dom 13/12 | 21:57 | 22:12 | 22:57 | 76° | 15 |

## 5. Comentario del club

<!-- COMENTARIO -->
> PENDIENTE: un socio debe escribir aquí su comentario (qué trabajó, qué oyó, qué recomienda
> para la semana). **El informe no se publica sin este párrafo.**
<!-- /COMENTARIO -->

---

### Fuentes

- NOAA SWPC — índices solares y geomagnéticos diarios, flujo de rayos X y fulguraciones de GOES, previsión a 3 y 27 días y previsión del ciclo solar (https://www.swpc.noaa.gov/)
- NRC Canada / DRAO Penticton — histórico diario del flujo F10.7 (https://www.spaceweather.gc.ca/)
- WSPRnet vía wspr.live (https://wspr.live/)
- Reverse Beacon Network (https://www.reversebeacon.net/)
- GIRO / DIDBase, Lowell GIRO Data Center (https://giro.uml.edu/), datos CC-BY-NC-SA 4.0 de las digisondas de Roquetes (Observatori de l'Ebre), Dourbes (RMI Bélgica)
- VOACAP (voacapl, port para Linux de J. Watson; https://github.com/jawatson/voacapl)
- WA7BNM Contest Calendar (https://www.contestcalendar.com/)
- International Meteor Organization — calendario de lluvias (https://www.imo.net/)
- CelesTrak — TLE de satélites de radioaficionado (https://celestrak.org/)
- Cálculos propios: SSN efectivo, distancias de círculo máximo, MUF por ley de la secante y
  orto/ocaso (algoritmo de NOAA).

<sub>Borrador generado automáticamente el 2026-12-07 19:49 UTC por el script del radioclub
EA1RKV. Las secciones sin datos indican que la fuente no respondió esta semana.</sub>
