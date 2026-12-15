# Propagación HF/VHF desde Vigo · semana 2026-W51

**EA1RKV · Unión de Radioaficionados de Vigo-Val Miñor** · estación de referencia
Vigo (IN52PE) · semana analizada: 7 de diciembre de 2026 – 13 de diciembre de 2026 ·
previsión: lun 14/12 – dom 20/12

> Este informe combina **lo que dice la teoría** (índices solares, predicciones) con **lo que pasó
> de verdad** (spots reales desde Galicia). Todas las horas en UTC salvo que se indique lo contrario.

## 1. El Sol y el campo geomagnético

- **Flujo solar (SFI):** media **115**, máximo 125, mínimo 105 ·
  tendencia frente a la semana anterior: **a la baja (-5 %)** (media previa 121).
- **SSN efectivo aproximado:** ≈ **58** (SSN ≈ 1,14·SFI − 73,2) · número de manchas observado (media): 68.
- **Campo geomagnético:** 🟢 **tranquilo** · Kp máximo **3,67** · Ap medio **6** (máx. 9).
- **Fulguraciones:** ninguna de clase M o X. Sin apagones de radio por fulguraciones.

| Día | SFI | Manchas | Ap | Kp máx. | |
|---|---:|---:|---:|---:|:-:|
| lun 7/12 | 125 | 96 | 9 | 3,00 | 🟢 |
| mar 8/12 | 121 | 86 | 5 | 2,00 | 🟢 |
| mié 9/12 | 119 | 73 | 7 | 2,67 | 🟢 |
| jue 10/12 | 119 | 63 | 6 | 2,33 | 🟢 |
| vie 11/12 | 111 | 66 | 8 | 3,00 | 🟢 |
| sáb 12/12 | 106 | 53 | 8 | 3,67 | 🟢 |
| dom 13/12 | 105 | 41 | 2 | 2,00 | 🟢 |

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

**Próximos 3 días** (NOAA, la previsión más fiable; emitida el lun 14/12 12:30 UTC):

| Día | Kp máx. previsto | | Prob. apagón de radio R1–R2 | Prob. apagón fuerte (R3+) |
|---|---:|:-:|---:|---:|
| lun 14/12 | 3,67 | 🟢 | 10 % | 1 % |
| mar 15/12 | 2,67 | 🟢 | 10 % | 1 % |
| mié 16/12 | 2,67 | 🟢 | 10 % | 1 % |

_R1–R2 = fulguración M (apagón menor o moderado en la cara diurna); R3+ = fulguración X._

**Esta semana:** SFI entre 90 y 100, Ap máximo 12 y
Kp máximo 4 (🟡 inquieto); días con Kp ≥ 4 previstos:
lun 14/12, jue 17/12.

![Previsión de NOAA a 27 días](prevision_27dias.png)

**Hasta el sáb 9/1:** SFI entre 90 y 130; posible
agitación geomagnética (Kp ≥ 4) el lun 14/12, jue 17/12, vie 25/12, sáb 26/12.
_Esta previsión se basa en que el Sol gira sobre sí mismo cada ~27 días: las regiones activas y
los agujeros coronales que vimos hace una rotación suelen «volver a asomarse». Por eso acierta
bastante con las tendencias, pero no puede anticipar una fulguración concreta._

**A largo plazo:** NOAA prevé para junio de 2027 un SFI medio mensual de
**114** (entre 101 y 125). Es decir, el ciclo 25 sigue
bajando: poco a poco, 10 m y 12 m abrirán menos días. **Ojo:** la media de los últimos
27 días (109) va **por debajo** del rango que NOAA preveía para este mes
(unos 121): el Sol se está apagando más
deprisa de lo esperado, y las bandas altas lo notarán.

## 2. Lo que pasó de verdad desde Galicia

Esta semana se registraron **354 085 spots**: 295 548 de WSPR con una
estación gallega en un extremo (5 estaciones en las cuadrículas IN52/IN53) y
58 537 de la Reverse Beacon Network en CW/RTTY con una estación del **distrito EA1** (el RBN
no da locator, así que no podemos separar Galicia de Asturias, Cantabria y Castilla y León).
Las bandas con más actividad fueron **80m** (156 677), **30m** (89 383), **160m** (48 096), **40m** (32 083), y la hora más movida, las **05 UTC**.

![Mapa de calor de spots por hora UTC y banda](heatmap_hora_banda.png)

_Cómo leerlo: cada casilla es una hora UTC en una banda; cuanto más oscura, más spots. Fíjate en
cómo las bandas altas (10–15 m) se «encienden» con el Sol y las bajas (40–80 m) de noche._

_La línea naranja es la **MUF(3000)F2 medida** por las ionosondas: por debajo de ella, la teoría dice
que la banda abre para un salto de 3 000 km. Si los spots siguen la línea, teoría y realidad coinciden._

### DX de la semana por banda

| Banda | Distancia | Estación gallega (WSPR) | Corresponsal | Locator | Continente | Cuándo | SNR |
|---|---:|---|---|---|---|---|---:|
| 160m | 6 545 km | EB1A | KG0VL (oyó a Galicia) | EN32wo | Norteamérica | vie 11/12 06:48 UTC | -23 dB |
| 80m | 18 000 km | EB1A | VK7FLYN (oyó a Galicia) | QE38lr | Oceanía | mar 8/12 19:00 UTC | -22 dB |
| 40m | 19 709 km | EB1A | ZL2CB (oyó a Galicia) | RE78jq | Oceanía | dom 13/12 17:42 UTC | -20 dB |
| 30m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | lun 7/12 07:58 UTC | -23 dB |
| 20m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | lun 7/12 07:40 UTC | -24 dB |

_Distancias de círculo máximo medidas desde IN52PE (WSPR)._

### Rutas por continente

Spots de WSPR (Galicia) y RBN (distrito EA1) juntos, por continente del corresponsal:

| Continente | Spots | 160m | 80m | 60m | 40m | 30m | 20m | 17m | 15m | 12m | 10m | 
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Europa | **317 781** | 46038 | 141050 | 473 | 28412 | 81748 | 15923 | 647 | 1635 | 101 | 1754 | 
| Norteamérica | **25 693** | 205 | 13099 | 131 | 2740 | 4356 | 2444 | 459 | 502 | 103 | 1654 | 
| África | **7 075** | 1852 | 2470 | 34 | 392 | 1841 | 276 | 38 | 72 | · | 100 | 
| Oceanía | **1 562** | · | 29 | · | 119 | 1274 | 112 | 2 | 6 | 2 | 18 | 
| Asia | **1 027** | 1 | 28 | · | 363 | 87 | 287 | 14 | 108 | 28 | 111 | 
| Sudamérica | **910** | · | 1 | · | 57 | 40 | 53 | 8 | 68 | 19 | 664 | 
| Antártida | **37** | · | · | · | · | 37 | · | · | · | · | · | 

![Rutas desde Vigo por rumbo y distancia](rutas_continentes.png)

_Mapa centrado en Vigo: el ángulo es el rumbo al que apuntaría tu antena y la distancia al centro,
los kilómetros. Solo WSPR, porque el RBN no da locator: cada punto es un locator distinto
(1 159 en total) y la cifra entre paréntesis es cuántos hay de cada continente. Por eso no
coincide con los spots de la tabla, que suman todos los spots de WSPR y RBN._

### La ionosfera medida

Datos de las digisondas de **Roquetes (Ebro)** (40,8° N), **Dourbes** (50,1° N).
Solo usamos ionogramas con confianza de autoescalado ≥ 70 % y descartamos los valores
que se salen de lo que marcan sus vecinos (los errores típicos del escalado automático).

#### ¿Hubo esporádica E esta semana?

No: la foEs no pasó de 4,4 MHz en Roquetes (Ebro), 4,5 MHz en Dourbes.
Hace falta más de ~5,6 MHz para 10 m y más de ~10 MHz para 6 m. La esporádica E es sobre todo cosa de
mayo a agosto (y un repunte menor en diciembre).

#### Teoría frente a realidad

Comparamos, hora a hora, lo que dice la MUF(3000) medida con lo que se oyó de verdad a 2 000–4 000 km
(un salto de F2) en 20m. **Coinciden en el 50 %** de las
24 casillas hora × banda. En 11 la MUF decía «abierta» pero
no hubo spots (poca actividad WSPR en esa banda y hora, o absorción). En 1
hubo spots aunque la MUF típica no llegaba, sobre todo en 20m: días mejores
que la mediana o esporádica E. La línea naranja del mapa de calor muestra lo mismo de un vistazo.

#### Notas curiosas (Roquetes (Ebro))

- La capa F2 tuvo su pico a **226 km** de altura a mediodía y a 319 km de noche.
- La capa F1 apareció de día, con foF1 de hasta 6,1 MHz (13:45 UTC).
- **Spread-F:** se vio en 7 noche(s) (12 h en total). Son irregularidades de la capa F que en la radio se notan como *flutter* y ecos, sobre todo en 40–80 m de madrugada.

## 3. Previsión para la semana (lun 14/12 – dom 20/12)

### DX: fiabilidad prevista (VOACAP)

**En FT8** (el modo más usado, y el más parecido a los spots WSPR/RBN de la sección 2): bandas con
fiabilidad media ≥ 50 % por franja horaria (UTC), la mejor primero. En cursiva, la mejor banda
cuando ninguna llega al 50 % (apertura posible pero poco fiable):

| Destino | km | Rumbo | 00–04 | 04–08 | 08–12 | 12–16 | 16–20 | 20–24 | 
|---|---:|---:|---|---|---|---|---|---|
| Norteamérica este (Nueva York) | 5 307 | 291° | 80m, 40m | 80m, 40m | 40m, 80m, 30m | 20m, 17m, 30m | 30m, 20m, 40m | 40m, 80m, 30m | 
| Caribe (Santo Domingo) | 6 288 | 265° | 40m, 80m, 30m | 40m, 80m, 30m | 40m, 30m | 17m, 20m, 15m | 20m, 17m, 30m | 40m, 30m, 80m | 
| Sudamérica (Buenos Aires) | 9 922 | 219° | 30m, 20m, 40m | 30m, 40m | 20m, 17m, 15m | 15m, 17m, 12m | 15m, 17m, 12m | 20m, 30m, 17m | 
| Japón (Tokio) | 10 780 | 25° | _30m (23 %)_ | — | _30m (29 %)_ | _30m (38 %)_ | 30m | 40m | 
| Oceanía (Sídney) | 18 035 | 69° | — | — | 12m | 15m | _20m (27 %)_ | — | 
| Sudáfrica (Johannesburgo) | 8 489 | 146° | 30m, 20m | _30m (28 %)_ | 15m, 12m | 12m, 10m, 15m | 15m, 17m, 12m | 30m, 20m, 17m | 

![Fiabilidad VOACAP por destino, banda y hora](voacap_fiabilidad.png)

**En CW** (a oído hace falta unos 14 dB más de señal que en FT8, así que se abren menos bandas):

| Destino | 00–04 | 04–08 | 08–12 | 12–16 | 16–20 | 20–24 | 
|---|---|---|---|---|---|---|
| Norteamérica este (Nueva York) | 80m, 40m | 40m, 80m | 40m | 20m, 17m | 20m, 30m | 40m | 
| Caribe (Santo Domingo) | 40m | 40m | 40m | 17m | 20m | 40m | 
| Sudamérica (Buenos Aires) | 30m | _30m (44 %)_ | _17m (42 %)_ | 15m | _15m (37 %)_ | _20m (44 %)_ | 
| Japón (Tokio) | — | — | — | — | _30m (26 %)_ | _40m (21 %)_ | 
| Oceanía (Sídney) | — | — | _12m (24 %)_ | — | — | — | 
| Sudáfrica (Johannesburgo) | _20m (42 %)_ | — | _12m (44 %)_ | 12m, 10m | 15m, 12m | 17m | 

_Supuestos: 100 W, dipolos de media onda a media longitud de onda de altura en los dos extremos,
ángulo de salida mínimo de 3° y ruido residencial. SSN usado: **34** (SSN efectivo del SFI previsto (94)).
En SSB hacen falta ~30 dB más que en FT8. VOACAP describe el promedio mensual: un día concreto puede
ir mucho mejor o peor._

### NVIS y contactos regionales (80 y 40 m)

Combinando Roquetes (Ebro), Dourbes y llevándolas a la latitud y la hora local de Vigo
(El Arenosillo sola, 5° más al sur, resulta algo optimista), la **foF2 mediana estimada en Vigo fue de
3,6 MHz** la
semana pasada: de 2,9 MHz de madrugada a 7,9 MHz hacia las
12 UTC. El pico de la
capa F2 estuvo de mediana a 260 km.

![foF2 por hora](fof2_arenosillo.png)

| Trayecto | sec φ | 80 m abierta | 40 m abierta | MUF (mín.–máx.) |
|---|---:|---|---|---|
| NVIS (Galicia, < 200 km) | 1,00 | 08–18 UTC | cerrada | 2,9–7,9 MHz |
| Vigo – Madrid (~460 km) | 1,33 | 00–06, 07–20 UTC | 08–17 UTC | 3,6–11,1 MHz |
| Vigo – Barcelona (~900 km) | 1,91 | 18–10 UTC · _absorción: 10–18 UTC_ | 08–18 UTC | 4,9–16,6 MHz |

**A 3 000 km** (un salto de F2, p. ej. Canarias–Escandinavia): la **MUF(3000)F2 medida** fue de
8,8 a 27,9 MHz (máxima hacia las 12 UTC).
20m: 08–18 UTC · 17m: 08–17 UTC · 15m: 09–17 UTC · 12m: 12–13 UTC · 10m: cerrada.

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

El jue 17/12, en Vigo amanece a las **07:57 UTC** y anochece a las **17:04 UTC**.
Durante el crepúsculo la absorción de la capa D desaparece antes de que se deshaga la capa F: es
el momento de buscar DX en 160, 80 y 40 m a lo largo del terminador.

| Destino | Orto DX | Ocaso DX | Terminador común (±45 min) | Noche en los dos extremos |
|---|---|---|---|---|
| Norteamérica este (Nueva York) | 12:14 | 21:30 | — | 21:29–07:57 |
| Caribe (Santo Domingo) | 11:05 | 22:06 | — | 22:06–07:57 |
| Sudamérica (Buenos Aires) | 08:35 | 23:03 | 07:50–08:42 UTC (orto Vigo / orto DX) | 23:03–07:57 |
| Japón (Tokio) | 21:44 | 07:29 | 07:12–08:14 UTC (orto Vigo / ocaso DX) | 17:04–21:45 |
| Oceanía (Sídney) | 18:39 | 09:03 | 08:18–08:42 UTC (orto Vigo / ocaso DX) | 17:04–18:39 |
| Sudáfrica (Johannesburgo) | 03:10 | 16:57 | 16:19–17:42 UTC (ocaso Vigo / ocaso DX) | 17:03–03:10 |

_El «terminador común» es la línea gris propiamente dicha (amanecer o anochecer a la vez en los dos
extremos). La «noche en los dos extremos» es la ventana para 160 y 80 m, y a menudo para 40 m._

## 4. Agenda y efemérides

### Concursos del fin de semana

| Concurso | Empieza (UTC) | Termina (UTC) | Horas |
|---|---|---|---:|
| [AGB-Party Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h4gu5) | vie 18/12 16:00 | vie 18/12 17:00 | 1 |
| [Russian 160-Meter DX Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003jm1yi) | vie 18/12 18:00 | vie 18/12 20:59 | 3 |
| [K1USN Slow Speed Test](https://www.contestcalendar.com/weeklycontdetails.php?ref=003he48p) | vie 18/12 20:00 | vie 18/12 21:00 | 1 |
| [Feld Hell Sprint](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h0lxw) | sáb 19/12 00:00 | sáb 19/12 23:59 | 24 |
| [OK DX RTTY Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h6tj0) | sáb 19/12 00:00 | dom 20/12 00:00 | 24 |
| [9A DX Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h5j8e) | sáb 19/12 14:00 | dom 20/12 14:00 | 24 |
| [ARRL Rookie Roundup, CW](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h5bqu) | dom 20/12 18:00 | dom 20/12 23:59 | 6 |
| [Run for the Bacon QRP Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h1ohd) | dom 20/12 23:00 | lun 21/12 01:00 | 2 |

### Lluvias de meteoros (meteor scatter en 6 m y 2 m)

- **Gemínidas** — máximo lun 14/12, THZ ≈ 150 · la más intensa del año · _activa esta semana_.
- **Úrsidas** — máximo mar 22/12 (dentro de 8 días), THZ ≈ 10 · _activa esta semana_.
- **Cuadrántidas** — máximo dom 3/1 (dentro de 20 días), THZ ≈ 110 · máximo corto (~6 h).

_Consejo: el meteor scatter funciona mejor al amanecer local, cuando la Tierra «barre» los
meteoros de frente. Modos: MSK144 (6 m/2 m) con WSJT-X._

### Pases de satélites desde Vigo

Los mejores pases (elevación máxima ≥ 30°) de cada satélite:

| Satélite | Día | AOS (UTC) | LOS (UTC) | Hora local | Elev. máx. | Min |
|---|---|---|---|---|---:|---:|
| SO-50 | lun 14/12 | 15:43 | 15:57 | 16:43 | 67° | 14 |
| ISS | mar 15/12 | 06:20 | 06:31 | 07:20 | 75° | 11 |
| AO-123 | mar 15/12 | 08:47 | 08:57 | 09:47 | 75° | 11 |
| AO-27 | mar 15/12 | 11:18 | 11:33 | 12:18 | 75° | 15 |
| RS-44 | mar 15/12 | 20:58 | 21:19 | 21:58 | 87° | 21 |
| AO-123 | mar 15/12 | 21:41 | 21:51 | 22:41 | 79° | 11 |
| AO-7 | mié 16/12 | 07:55 | 08:17 | 08:55 | 85° | 22 |
| RS-44 | mié 16/12 | 09:37 | 09:57 | 10:37 | 80° | 20 |
| FO-29 | mié 16/12 | 19:12 | 19:32 | 20:12 | 70° | 20 |
| AO-27 | mié 16/12 | 22:06 | 22:21 | 23:06 | 89° | 15 |
| ISS | jue 17/12 | 11:13 | 11:24 | 12:13 | 88° | 11 |
| SO-50 | jue 17/12 | 14:54 | 15:08 | 15:54 | 67° | 14 |
| AO-7 | vie 18/12 | 07:47 | 08:10 | 08:47 | 88° | 22 |
| FO-29 | vie 18/12 | 19:06 | 19:27 | 20:06 | 74° | 21 |
| ISS | sáb 19/12 | 04:44 | 04:55 | 05:44 | 79° | 11 |
| AO-27 | sáb 19/12 | 22:16 | 22:31 | 23:16 | 74° | 15 |
| AO-7 | dom 20/12 | 07:40 | 08:02 | 08:40 | 81° | 22 |
| AO-123 | dom 20/12 | 08:59 | 09:10 | 09:59 | 71° | 11 |
| RS-44 | dom 20/12 | 09:19 | 09:39 | 10:19 | 89° | 20 |
| SO-50 | dom 20/12 | 14:06 | 14:20 | 15:06 | 67° | 14 |
| FO-29 | dom 20/12 | 19:01 | 19:22 | 20:01 | 78° | 21 |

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

<sub>Borrador generado automáticamente el 2026-12-15 02:00 UTC por el script del radioclub
EA1RKV. Las secciones sin datos indican que la fuente no respondió esta semana.</sub>
