# Propagación HF/VHF desde Vigo · semana 2026-W53

**EA1RKV · Unión de Radioaficionados de Vigo-Val Miñor** · estación de referencia
Vigo (IN52PE) · semana analizada: 21 de diciembre de 2026 – 27 de diciembre de 2026 ·
previsión: lun 28/12 – dom 3/1

> Este informe combina **lo que dice la teoría** (índices solares, predicciones) con **lo que pasó
> de verdad** (spots reales desde Galicia). Todas las horas en UTC salvo que se indique lo contrario.

## 1. El Sol y el campo geomagnético

- **Flujo solar (SFI):** media **92**, máximo 103, mínimo 84 ·
  tendencia frente a la semana anterior: **al alza (+4 %)** (media previa 88).
- **SSN efectivo aproximado:** ≈ **31** (SSN ≈ 1,14·SFI − 73,2) · número de manchas observado (media): 33.
- **Campo geomagnético:** 🔴 **tormenta geomagnética (G1)** · Kp máximo **5,67** · Ap medio **13** (máx. 44) · 2 día(s) con Kp ≥ 4.
- **Fulguraciones:** ninguna de clase M o X. Sin apagones de radio por fulguraciones.

| Día | SFI | Manchas | Ap | Kp máx. | |
|---|---:|---:|---:|---:|:-:|
| lun 21/12 | 84 | 27 | 7 | 2,33 | 🟢 |
| mar 22/12 | 87 | 15 | 3 | 1,00 | 🟢 |
| mié 23/12 | 88 | 25 | 16 | 4,67 | 🟡 |
| jue 24/12 | 92 | 24 | 44 | 5,67 | 🔴 |
| vie 25/12 | 96 | 24 | 14 | 3,33 | 🟢 |
| sáb 26/12 | 92 | 52 | 5 | 2,33 | 🟢 |
| dom 27/12 | 103 | 61 | 5 | 2,00 | 🟢 |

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

**Próximos 3 días** (NOAA, la previsión más fiable; emitida el lun 28/12 12:30 UTC):

| Día | Kp máx. previsto | | Prob. apagón de radio R1–R2 | Prob. apagón fuerte (R3+) |
|---|---:|:-:|---:|---:|
| lun 28/12 | 1,67 | 🟢 | 5 % | 1 % |
| mar 29/12 | 1,67 | 🟢 | 5 % | 1 % |
| mié 30/12 | 1,67 | 🟢 | 5 % | 1 % |

_R1–R2 = fulguración M (apagón menor o moderado en la cara diurna); R3+ = fulguración X._

**Esta semana:** SFI entre 105 y 120, Ap máximo 10 y
Kp máximo 3 (🟢 tranquilo).

![Previsión de NOAA a 27 días](prevision_27dias.png)

**Hasta el sáb 23/1:** SFI entre 90 y 120; posible
agitación geomagnética (Kp ≥ 4) el mar 19/1, mié 20/1.
_Esta previsión se basa en que el Sol gira sobre sí mismo cada ~27 días: las regiones activas y
los agujeros coronales que vimos hace una rotación suelen «volver a asomarse». Por eso acierta
bastante con las tendencias, pero no puede anticipar una fulguración concreta._

**A largo plazo:** NOAA prevé para junio de 2027 un SFI medio mensual de
**114** (entre 101 y 125). Es decir, el ciclo 25 sigue
bajando: poco a poco, 10 m y 12 m abrirán menos días. **Ojo:** la media de los últimos
27 días (104) va **por debajo** del rango que NOAA preveía para este mes
(unos 121): el Sol se está apagando más
deprisa de lo esperado, y las bandas altas lo notarán.

## 2. Lo que pasó de verdad desde Galicia

Esta semana se registraron **360 680 spots**: 295 033 de WSPR con una
estación gallega en un extremo (5 estaciones en las cuadrículas IN52/IN53) y
65 647 de la Reverse Beacon Network en CW/RTTY con una estación del **distrito EA1** (el RBN
no da locator, así que no podemos separar Galicia de Asturias, Cantabria y Castilla y León).
Las bandas con más actividad fueron **40m** (127 813), **80m** (69 573), **60m** (58 042), **20m** (51 092), y la hora más movida, las **03 UTC**.

![Mapa de calor de spots por hora UTC y banda](heatmap_hora_banda.png)

_Cómo leerlo: cada casilla es una hora UTC en una banda; cuanto más oscura, más spots. Fíjate en
cómo las bandas altas (10–15 m) se «encienden» con el Sol y las bajas (40–80 m) de noche._

_La línea naranja es la **MUF(3000)F2 medida** por las ionosondas: por debajo de ella, la teoría dice
que la banda abre para un salto de 3 000 km. Si los spots siguen la línea, teoría y realidad coinciden._

### DX de la semana por banda

| Banda | Distancia | Estación gallega (WSPR) | Corresponsal | Locator | Continente | Cuándo | SNR |
|---|---:|---|---|---|---|---|---:|
| 80m | 11 108 km | EA1DAV | DP0POL (oído desde Galicia) | ID92 | África | lun 21/12 21:02 UTC | -24 dB |
| 60m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | vie 25/12 07:28 UTC | -27 dB |
| 40m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | vie 25/12 08:12 UTC | -27 dB |
| 30m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | dom 27/12 08:28 UTC | -23 dB |
| 20m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | dom 27/12 05:26 UTC | -26 dB |
| 17m | 18 000 km | EB1A | VK7FLYN (oyó a Galicia) | QE38lr | Oceanía | vie 25/12 13:40 UTC | -24 dB |
| 15m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | lun 21/12 08:48 UTC | -21 dB |

_Distancias de círculo máximo medidas desde IN52PE (WSPR)._

### Rutas por continente

Spots de WSPR (Galicia) y RBN (distrito EA1) juntos, por continente del corresponsal:

| Continente | Spots | 160m | 80m | 60m | 40m | 30m | 20m | 17m | 15m | 12m | 10m | 
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Europa | **308 209** | 4374 | 64214 | 49412 | 113299 | 28796 | 37682 | 7614 | 2785 | 16 | 17 | 
| Norteamérica | **38 490** | 847 | 3598 | 6535 | 10704 | 2451 | 10319 | 1583 | 2449 | 3 | 1 | 
| África | **7 516** | 17 | 1228 | 2059 | 1804 | 727 | 1015 | 550 | 109 | 2 | 5 | 
| Asia | **3 105** | 11 | 516 | 2 | 1012 | 63 | 1099 | 156 | 245 | 1 | · | 
| Oceanía | **2 490** | · | 6 | 34 | 813 | 380 | 801 | 183 | 273 | · | · | 
| Sudamérica | **580** | 41 | 11 | · | 86 | 43 | 135 | 28 | 227 | 4 | 5 | 
| Antártida | **290** | · | · | · | 95 | 126 | 41 | 27 | 1 | · | · | 

![Rutas desde Vigo por rumbo y distancia](rutas_continentes.png)

_Mapa centrado en Vigo: el ángulo es el rumbo al que apuntaría tu antena y la distancia al centro,
los kilómetros. Solo WSPR, porque el RBN no da locator: cada punto es un locator distinto
(1 576 en total) y la cifra entre paréntesis es cuántos hay de cada continente. Por eso no
coincide con los spots de la tabla, que suman todos los spots de WSPR y RBN._

### La ionosfera medida

Datos de las digisondas de **Roquetes (Ebro)** (40,8° N), **Dourbes** (50,1° N).
Solo usamos ionogramas con confianza de autoescalado ≥ 70 % y descartamos los valores
que se salen de lo que marcan sus vecinos (los errores típicos del escalado automático).

#### ¿Hubo esporádica E esta semana?

No: la foEs no pasó de 5,1 MHz en Roquetes (Ebro), 4,0 MHz en Dourbes.
Hace falta más de ~5,6 MHz para 10 m y más de ~10 MHz para 6 m. La esporádica E es sobre todo cosa de
mayo a agosto (y un repunte menor en diciembre).

#### Teoría frente a realidad

Comparamos, hora a hora, lo que dice la MUF(3000) medida con lo que se oyó de verdad a 2 000–4 000 km
(un salto de F2) en 20m, 17m, 15m. **Coinciden en el 69 %** de las
72 casillas hora × banda. En 1 la MUF decía «abierta» pero
no hubo spots (poca actividad WSPR en esa banda y hora, o absorción). En 21
hubo spots aunque la MUF típica no llegaba, sobre todo en 20m y 15m: días mejores
que la mediana o esporádica E. La línea naranja del mapa de calor muestra lo mismo de un vistazo.

#### Notas curiosas (Roquetes (Ebro))

- La capa F2 tuvo su pico a **213 km** de altura a mediodía y a 311 km de noche.
- La capa F1 apareció de día, con foF1 de hasta 4,9 MHz (10:15 UTC).
- **Spread-F:** se vio en 8 noche(s) (25 h en total). Son irregularidades de la capa F que en la radio se notan como *flutter* y ecos, sobre todo en 40–80 m de madrugada.

## 3. Previsión para la semana (lun 28/12 – dom 3/1)

### DX: fiabilidad prevista (VOACAP)

**En FT8** (el modo más usado, y el más parecido a los spots WSPR/RBN de la sección 2): bandas con
fiabilidad media ≥ 50 % por franja horaria (UTC), la mejor primero. En cursiva, la mejor banda
cuando ninguna llega al 50 % (apertura posible pero poco fiable):

| Destino | km | Rumbo | 00–04 | 04–08 | 08–12 | 12–16 | 16–20 | 20–24 | 
|---|---:|---:|---|---|---|---|---|---|
| Norteamérica este (Nueva York) | 5 307 | 291° | 80m, 40m, 30m | 80m, 40m, 30m | 40m, 30m, 80m | 20m, 17m, 30m | 20m, 30m, 17m | 40m, 30m, 80m | 
| Caribe (Santo Domingo) | 6 288 | 265° | 40m, 80m, 30m | 40m, 80m, 30m | 30m, 40m | 17m, 15m, 20m | 20m, 17m, 15m | 40m, 30m, 20m | 
| Sudamérica (Buenos Aires) | 9 922 | 219° | 20m, 30m, 17m | 30m, 40m | 17m, 20m, 15m | 15m, 12m, 17m | 15m, 12m, 17m | 17m, 20m, 15m | 
| Japón (Tokio) | 10 780 | 25° | _30m (30 %)_ | — | _20m (38 %)_ | _30m (42 %)_ | 30m | _40m (50 %)_ | 
| Oceanía (Sídney) | 18 035 | 69° | — | — | 12m | 12m, 15m | _20m (43 %)_ | — | 
| Sudáfrica (Johannesburgo) | 8 489 | 146° | 30m, 20m, 40m | _20m (31 %)_ | 15m, 12m | 12m, 10m, 15m | 15m, 12m, 17m | 20m, 30m, 17m | 

![Fiabilidad VOACAP por destino, banda y hora](voacap_fiabilidad.png)

**En CW** (a oído hace falta unos 14 dB más de señal que en FT8, así que se abren menos bandas):

| Destino | 00–04 | 04–08 | 08–12 | 12–16 | 16–20 | 20–24 | 
|---|---|---|---|---|---|---|
| Norteamérica este (Nueva York) | 40m, 80m | 40m, 80m | 40m, 30m | 20m, 17m, 15m | 20m, 17m, 30m | 40m, 30m | 
| Caribe (Santo Domingo) | 40m | 40m | _40m (48 %)_ | 17m, 15m | 20m, 17m | 40m, 30m | 
| Sudamérica (Buenos Aires) | 20m | _30m (49 %)_ | _17m (45 %)_ | 15m | 12m | 17m | 
| Japón (Tokio) | — | — | — | — | _30m (37 %)_ | _30m (22 %)_ | 
| Oceanía (Sídney) | — | — | _12m (27 %)_ | _12m (33 %)_ | — | — | 
| Sudáfrica (Johannesburgo) | _20m (46 %)_ | — | _15m (47 %)_ | 10m, 12m | 12m, 15m, 10m | 17m, 15m, 20m | 

_Supuestos: 100 W, dipolos de media onda a media longitud de onda de altura en los dos extremos,
ángulo de salida mínimo de 3° y ruido residencial. SSN usado: **58** (SSN efectivo del SFI previsto (115)).
En SSB hacen falta ~30 dB más que en FT8. VOACAP describe el promedio mensual: un día concreto puede
ir mucho mejor o peor._

### NVIS y contactos regionales (80 y 40 m)

Combinando Roquetes (Ebro), Dourbes y llevándolas a la latitud y la hora local de Vigo
(El Arenosillo sola, 5° más al sur, resulta algo optimista), la **foF2 mediana estimada en Vigo fue de
3,4 MHz** la
semana pasada: de 2,7 MHz de madrugada a 6,7 MHz hacia las
12 UTC. El pico de la
capa F2 estuvo de mediana a 250 km.

![foF2 por hora](fof2_arenosillo.png)

| Trayecto | sec φ | 80 m abierta | 40 m abierta | MUF (mín.–máx.) |
|---|---:|---|---|---|
| NVIS (Galicia, < 200 km) | 1,00 | 08–18 UTC | cerrada | 2,7–6,7 MHz |
| Vigo – Madrid (~460 km) | 1,35 | 00–06, 07–21 UTC | 09–17 UTC | 3,6–9,8 MHz |
| Vigo – Barcelona (~900 km) | 1,96 | 19–10 UTC · _absorción: 10–19 UTC_ | 08–18 UTC | 5,2–14,9 MHz |

**A 3 000 km** (un salto de F2, p. ej. Canarias–Escandinavia): la **MUF(3000)F2 medida** fue de
9,2 a 24,3 MHz (máxima hacia las 12 UTC).
20m: 08–18 UTC · 17m: 09–17 UTC · 15m: 11–15 UTC · 12m: cerrada · 10m: cerrada.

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

El jue 31/12, en Vigo amanece a las **08:03 UTC** y anochece a las **17:12 UTC**.
Durante el crepúsculo la absorción de la capa D desaparece antes de que se deshaga la capa F: es
el momento de buscar DX en 160, 80 y 40 m a lo largo del terminador.

| Destino | Orto DX | Ocaso DX | Terminador común (±45 min) | Noche en los dos extremos |
|---|---|---|---|---|
| Norteamérica este (Nueva York) | 12:19 | 21:38 | — | 21:37–08:03 |
| Caribe (Santo Domingo) | 11:11 | 22:14 | — | 22:13–08:03 |
| Sudamérica (Buenos Aires) | 08:43 | 23:09 | 07:58–08:48 UTC (orto Vigo / orto DX) | 23:09–08:03 |
| Japón (Tokio) | 21:50 | 07:37 | 07:18–08:22 UTC (orto Vigo / ocaso DX) | 17:12–21:50 |
| Oceanía (Sídney) | 18:46 | 09:09 | 08:24–08:48 UTC (orto Vigo / ocaso DX) | 17:12–18:47 |
| Sudáfrica (Johannesburgo) | 03:18 | 17:03 | 16:27–17:48 UTC (ocaso Vigo / ocaso DX) | 17:11–03:18 |

_El «terminador común» es la línea gris propiamente dicha (amanecer o anochecer a la vez en los dos
extremos). La «noche en los dos extremos» es la ventana para 160 y 80 m, y a menudo para 40 m._

## 4. Agenda y efemérides

### Concursos del fin de semana

| Concurso | Empieza (UTC) | Termina (UTC) | Horas |
|---|---|---|---:|
| [AGCW VHF/UHF Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003hy1h2) | vie 1/1 14:00 | vie 1/1 18:00 | 4 |
| [IRTS 80m Counties Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003i3mic) | vie 1/1 17:00 | vie 1/1 18:00 | 1 |
| [K1USN Slow Speed Test](https://www.contestcalendar.com/weeklycontdetails.php?ref=003i8zcp) | vie 1/1 20:00 | vie 1/1 21:00 | 1 |
| [PODXS 070 Club PSKFest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003i0ttn) | sáb 2/1 00:00 | dom 3/1 00:00 | 24 |
| [Marconi Club ARI Loano QSO Party Day](https://www.contestcalendar.com/weeklycontdetails.php?ref=003hrenq) | sáb 2/1 07:00 | sáb 2/1 21:00 | 14 |
| [WW PMC Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003i2bzr) | sáb 2/1 12:00 | dom 3/1 12:00 | 24 |
| [FT4 Field Day](https://www.contestcalendar.com/weeklycontdetails.php?ref=003inrud) | sáb 2/1 12:00 | dom 3/1 12:00 | 24 |
| [RSGB AFS Contest, CW](https://www.contestcalendar.com/weeklycontdetails.php?ref=003hwz7n) | sáb 2/1 13:00 | sáb 2/1 17:00 | 4 |
| [ARRL Kids Day](https://www.contestcalendar.com/weeklycontdetails.php?ref=003hygww) | sáb 2/1 18:00 | sáb 2/1 23:59 | 6 |
| [ARRL RTTY Roundup](https://www.contestcalendar.com/weeklycontdetails.php?ref=003hyomh) | sáb 2/1 18:00 | lun 4/1 00:00 | 30 |
| [EUCW 160m Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003hzjhn) | sáb 2/1 20:00 | dom 3/1 07:00 | 11 |
| [FOC Old School Classic 1960s QSO Party](https://www.contestcalendar.com/weeklycontdetails.php?ref=003i3esz) | dom 3/1 12:00 | lun 4/1 12:00 | 24 |

### Lluvias de meteoros (meteor scatter en 6 m y 2 m)

- **Cuadrántidas** — máximo dom 3/1 (dentro de 6 días), THZ ≈ 110 · máximo corto (~6 h) · _activa esta semana_.

_Consejo: el meteor scatter funciona mejor al amanecer local, cuando la Tierra «barre» los
meteoros de frente. Modos: MSK144 (6 m/2 m) con WSJT-X._

### Pases de satélites desde Vigo

Los mejores pases (elevación máxima ≥ 30°) de cada satélite:

| Satélite | Día | AOS (UTC) | LOS (UTC) | Hora local | Elev. máx. | Min |
|---|---|---|---|---|---:|---:|
| FO-29 | lun 28/12 | 05:47 | 06:05 | 06:47 | 89° | 18 |
| AO-123 | lun 28/12 | 09:00 | 09:11 | 10:00 | 69° | 11 |
| AO-7 | lun 28/12 | 18:11 | 18:33 | 19:11 | 79° | 22 |
| FO-29 | lun 28/12 | 18:39 | 19:00 | 19:39 | 84° | 21 |
| ISS | mar 29/12 | 06:23 | 06:34 | 07:23 | 73° | 11 |
| SO-50 | mar 29/12 | 11:40 | 11:54 | 12:40 | 66° | 14 |
| AO-27 | mar 29/12 | 22:14 | 22:29 | 23:14 | 77° | 15 |
| FO-29 | mié 30/12 | 05:41 | 06:00 | 06:41 | 86° | 18 |
| RS-44 | mié 30/12 | 19:20 | 19:42 | 20:20 | 86° | 22 |
| ISS | mié 30/12 | 23:54 | 00:05 | 00:54 | 85° | 11 |
| AO-7 | jue 31/12 | 07:57 | 08:20 | 08:57 | 84° | 22 |
| RS-44 | jue 31/12 | 08:00 | 08:19 | 09:00 | 81° | 20 |
| AO-123 | jue 31/12 | 08:49 | 09:00 | 09:49 | 80° | 11 |
| AO-123 | jue 31/12 | 21:43 | 21:54 | 22:43 | 83° | 11 |
| SO-50 | vie 1/1 | 10:51 | 11:05 | 11:51 | 66° | 14 |
| AO-27 | vie 1/1 | 11:05 | 11:20 | 12:05 | 84° | 15 |
| AO-7 | sáb 2/1 | 07:50 | 08:12 | 08:50 | 89° | 22 |
| SO-50 | sáb 2/1 | 19:37 | 19:50 | 20:37 | 65° | 13 |
| AO-27 | sáb 2/1 | 21:53 | 22:08 | 22:53 | 70° | 15 |
| RS-44 | dom 3/1 | 19:01 | 19:23 | 20:01 | 78° | 22 |
| ISS | dom 3/1 | 22:17 | 22:27 | 23:17 | 79° | 11 |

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

<sub>Borrador generado automáticamente el 2026-12-28 16:55 UTC por el script del radioclub
EA1RKV. Las secciones sin datos indican que la fuente no respondió esta semana.</sub>
