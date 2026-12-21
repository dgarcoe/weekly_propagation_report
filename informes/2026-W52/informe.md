# Propagación HF/VHF desde Vigo · semana 2026-W52

**EA1RKV · Unión de Radioaficionados de Vigo-Val Miñor** · estación de referencia
Vigo (IN52PE) · semana analizada: 14 de diciembre de 2026 – 20 de diciembre de 2026 ·
previsión: lun 21/12 – dom 27/12

> Este informe combina **lo que dice la teoría** (índices solares, predicciones) con **lo que pasó
> de verdad** (spots reales desde Galicia). Todas las horas en UTC salvo que se indique lo contrario.

## 1. El Sol y el campo geomagnético

- **Flujo solar (SFI):** media **88**, máximo 98, mínimo 82 ·
  tendencia frente a la semana anterior: **a la baja (-23 %)** (media previa 115).
- **SSN efectivo aproximado:** ≈ **27** (SSN ≈ 1,14·SFI − 73,2) · número de manchas observado (media): 38.
- **Campo geomagnético:** 🟢 **tranquilo** · Kp máximo **3,67** · Ap medio **7** (máx. 13).
- **Fulguraciones:** ninguna de clase M o X. Sin apagones de radio por fulguraciones.

| Día | SFI | Manchas | Ap | Kp máx. | |
|---|---:|---:|---:|---:|:-:|
| lun 14/12 | 98 | 42 | 10 | 2,67 | 🟢 |
| mar 15/12 | 93 | 38 | 13 | 3,67 | 🟢 |
| mié 16/12 | 89 | 25 | 7 | 2,33 | 🟢 |
| jue 17/12 | 86 | 30 | 5 | 2,33 | 🟢 |
| vie 18/12 | 86 | 55 | 4 | 1,67 | 🟢 |
| sáb 19/12 | 84 | 43 | 5 | 2,67 | 🟢 |
| dom 20/12 | 82 | 35 | 6 | 3,00 | 🟢 |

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

**Próximos 3 días** (NOAA, la previsión más fiable; emitida el lun 21/12 12:30 UTC):

| Día | Kp máx. previsto | | Prob. apagón de radio R1–R2 | Prob. apagón fuerte (R3+) |
|---|---:|:-:|---:|---:|
| lun 21/12 | 4,67 | 🟡 | 1 % | 1 % |
| mar 22/12 | 3,67 | 🟢 | 1 % | 1 % |
| mié 23/12 | 2,67 | 🟢 | 1 % | 1 % |

_R1–R2 = fulguración M (apagón menor o moderado en la cara diurna); R3+ = fulguración X._

**Esta semana:** SFI entre 78 y 84, Ap máximo 25 y
Kp máximo 5 (🔴 tormenta geomagnética (G1)); días con Kp ≥ 4 previstos:
lun 21/12, mar 22/12, sáb 26/12.

![Previsión de NOAA a 27 días](prevision_27dias.png)

**Hasta el sáb 16/1:** SFI entre 78 y 125; posible
agitación geomagnética (Kp ≥ 4) el lun 21/12, mar 22/12, sáb 26/12, jue 31/12, dom 10/1, lun 11/1.
_Esta previsión se basa en que el Sol gira sobre sí mismo cada ~27 días: las regiones activas y
los agujeros coronales que vimos hace una rotación suelen «volver a asomarse». Por eso acierta
bastante con las tendencias, pero no puede anticipar una fulguración concreta._

**A largo plazo:** NOAA prevé para junio de 2027 un SFI medio mensual de
**114** (entre 101 y 125). Es decir, el ciclo 25 sigue
bajando: poco a poco, 10 m y 12 m abrirán menos días. **Ojo:** la media de los últimos
27 días (105) va **por debajo** del rango que NOAA preveía para este mes
(unos 121): el Sol se está apagando más
deprisa de lo esperado, y las bandas altas lo notarán.

## 2. Lo que pasó de verdad desde Galicia

Esta semana se registraron **389 717 spots**: 294 537 de WSPR con una
estación gallega en un extremo (8 estaciones en las cuadrículas IN52/IN53) y
95 180 de la Reverse Beacon Network en CW/RTTY con una estación del **distrito EA1** (el RBN
no da locator, así que no podemos separar Galicia de Asturias, Cantabria y Castilla y León).
Las bandas con más actividad fueron **40m** (142 783), **80m** (90 599), **20m** (89 399), **30m** (35 211), y la hora más movida, las **08 UTC**.

![Mapa de calor de spots por hora UTC y banda](heatmap_hora_banda.png)

_Cómo leerlo: cada casilla es una hora UTC en una banda; cuanto más oscura, más spots. Fíjate en
cómo las bandas altas (10–15 m) se «encienden» con el Sol y las bajas (40–80 m) de noche._

_La línea naranja es la **MUF(3000)F2 medida** por las ionosondas: por debajo de ella, la teoría dice
que la banda abre para un salto de 3 000 km. Si los spots siguen la línea, teoría y realidad coinciden._

### DX de la semana por banda

| Banda | Distancia | Estación gallega (WSPR) | Corresponsal | Locator | Continente | Cuándo | SNR |
|---|---:|---|---|---|---|---|---:|
| 80m | 18 000 km | EB1A | VK7FLYN (oyó a Galicia) | QE38lr | Oceanía | vie 18/12 18:48 UTC | -24 dB |
| 40m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | mié 16/12 08:06 UTC | -25 dB |
| 30m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | jue 17/12 16:50 UTC | -26 dB |
| 20m | 19 869 km | EB1A | ZL3RCK (oyó a Galicia) | RE66ft | Oceanía | dom 20/12 08:08 UTC | -12 dB |
| 17m | 18 000 km | EB1A | VK7JJ (oyó a Galicia) | QE38lr | Oceanía | dom 20/12 12:48 UTC | -24 dB |
| 15m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | lun 14/12 08:10 UTC | -26 dB |

_Distancias de círculo máximo medidas desde IN52PE (WSPR)._

### Rutas por continente

Spots de WSPR (Galicia) y RBN (distrito EA1) juntos, por continente del corresponsal:

| Continente | Spots | 160m | 80m | 60m | 40m | 30m | 20m | 17m | 15m | 12m | 10m | 
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Europa | **325 018** | 3098 | 81458 | 376 | 120609 | 31923 | 71933 | 3418 | 12095 | 25 | 82 | 
| Norteamérica | **50 791** | 119 | 7089 | 58 | 18226 | 2091 | 13430 | 1084 | 8547 | 13 | 134 | 
| África | **6 569** | 45 | 1486 | 13 | 2029 | 667 | 1424 | 184 | 704 | 2 | 15 | 
| Oceanía | **2 978** | · | 13 | · | 765 | 457 | 1347 | 69 | 326 | · | 1 | 
| Asia | **2 808** | 182 | 532 | · | 809 | 37 | 898 | 58 | 280 | 1 | 11 | 
| Sudamérica | **1 471** | 8 | 21 | 9 | 309 | 11 | 361 | 33 | 669 | 7 | 43 | 
| Antártida | **82** | · | · | · | 36 | 25 | 6 | 15 | · | · | · | 

![Rutas desde Vigo por rumbo y distancia](rutas_continentes.png)

_Mapa centrado en Vigo: el ángulo es el rumbo al que apuntaría tu antena y la distancia al centro,
los kilómetros. Solo WSPR, porque el RBN no da locator: cada punto es un locator distinto
(1 583 en total) y la cifra entre paréntesis es cuántos hay de cada continente. Por eso no
coincide con los spots de la tabla, que suman todos los spots de WSPR y RBN._

### La ionosfera medida

Datos de las digisondas de **Roquetes (Ebro)** (40,8° N), **Dourbes** (50,1° N).
Solo usamos ionogramas con confianza de autoescalado ≥ 70 % y descartamos los valores
que se salen de lo que marcan sus vecinos (los errores típicos del escalado automático).

#### ¿Hubo esporádica E esta semana?

**Algo:** la foEs pasó de 5,6 MHz, lo bastante para aperturas cortas en 10 m, pero no llegó a 6 m.

| Ionosonda | Día | Desde | Hasta (UTC) | foEs máx. | MUF Es (~1 800 km) | Banda | Spots WSPR |
|---|---|---|---|---:|---:|---|---:|
| Dourbes | mié 16/12 | 10:25 | 10:25 | 5,6 MHz | 28 MHz | 10m | 0 |
| Roquetes (Ebro) | sáb 19/12 | 14:30 | 14:30 | 5,6 MHz | 28 MHz | 10m | 0 |

_La MUF de la Es para un salto de 1 500–2 000 km es unas 5 veces la foEs. «Spots WSPR»: spots de esa
banda a 800–2 500 km desde Galicia durante el episodio._

#### Teoría frente a realidad

Comparamos, hora a hora, lo que dice la MUF(3000) medida con lo que se oyó de verdad a 2 000–4 000 km
(un salto de F2) en 20m, 17m, 15m. **Coinciden en el 74 %** de las
72 casillas hora × banda. En 1 la MUF decía «abierta» pero
no hubo spots (poca actividad WSPR en esa banda y hora, o absorción). En 18
hubo spots aunque la MUF típica no llegaba, sobre todo en 20m y 15m: días mejores
que la mediana o esporádica E. La línea naranja del mapa de calor muestra lo mismo de un vistazo.

#### Notas curiosas (Roquetes (Ebro))

- La capa F2 tuvo su pico a **215 km** de altura a mediodía y a 312 km de noche.
- La capa F1 apareció de día, con foF1 de hasta 4,5 MHz (10:15 UTC).
- **Spread-F:** se vio en 7 noche(s) (21 h en total). Son irregularidades de la capa F que en la radio se notan como *flutter* y ecos, sobre todo en 40–80 m de madrugada.

## 3. Previsión para la semana (lun 21/12 – dom 27/12)

### DX: fiabilidad prevista (VOACAP)

**En FT8** (el modo más usado, y el más parecido a los spots WSPR/RBN de la sección 2): bandas con
fiabilidad media ≥ 50 % por franja horaria (UTC), la mejor primero. En cursiva, la mejor banda
cuando ninguna llega al 50 % (apertura posible pero poco fiable):

| Destino | km | Rumbo | 00–04 | 04–08 | 08–12 | 12–16 | 16–20 | 20–24 | 
|---|---:|---:|---|---|---|---|---|---|
| Norteamérica este (Nueva York) | 5 307 | 291° | 80m, 40m | 80m, 40m | 40m, 80m | 20m, 30m, 17m | 30m, 20m, 40m | 80m, 40m, 30m | 
| Caribe (Santo Domingo) | 6 288 | 265° | 80m, 40m | 40m, 80m | 40m, 30m | 20m, 17m | 20m, 30m | 40m, 30m, 80m | 
| Sudamérica (Buenos Aires) | 9 922 | 219° | 30m, 20m, 40m | 30m, 40m | 20m, 17m | 15m, 17m, 12m | 15m, 17m | 30m, 20m | 
| Japón (Tokio) | 10 780 | 25° | — | — | _30m (34 %)_ | _30m (34 %)_ | 40m | 40m | 
| Oceanía (Sídney) | 18 035 | 69° | — | — | 15m | _15m (49 %)_ | — | — | 
| Sudáfrica (Johannesburgo) | 8 489 | 146° | 30m, 20m | _30m (24 %)_ | 15m, 12m, 10m | 12m, 10m, 15m | 17m, 15m, 20m | 30m, 20m, 17m | 

![Fiabilidad VOACAP por destino, banda y hora](voacap_fiabilidad.png)

**En CW** (a oído hace falta unos 14 dB más de señal que en FT8, así que se abren menos bandas):

| Destino | 00–04 | 04–08 | 08–12 | 12–16 | 16–20 | 20–24 | 
|---|---|---|---|---|---|---|
| Norteamérica este (Nueva York) | 80m, 40m | 80m, 40m | 40m | 20m | 30m, 20m | 40m | 
| Caribe (Santo Domingo) | 40m | 40m | 40m | _20m (36 %)_ | _20m (32 %)_ | 40m | 
| Sudamérica (Buenos Aires) | _30m (46 %)_ | _30m (36 %)_ | _17m (40 %)_ | 15m | _15m (45 %)_ | _20m (26 %)_ | 
| Japón (Tokio) | — | — | — | — | — | _40m (32 %)_ | 
| Oceanía (Sídney) | — | — | — | _15m (24 %)_ | — | — | 
| Sudáfrica (Johannesburgo) | _20m (36 %)_ | — | _15m (48 %)_ | 12m, 10m | 15m | _20m (47 %)_ | 

_Supuestos: 100 W, dipolos de media onda a media longitud de onda de altura en los dos extremos,
ángulo de salida mínimo de 3° y ruido residencial. SSN usado: **19** (SSN efectivo del SFI previsto (81)).
En SSB hacen falta ~30 dB más que en FT8. VOACAP describe el promedio mensual: un día concreto puede
ir mucho mejor o peor._

### NVIS y contactos regionales (80 y 40 m)

Combinando Roquetes (Ebro), Dourbes y llevándolas a la latitud y la hora local de Vigo
(El Arenosillo sola, 5° más al sur, resulta algo optimista), la **foF2 mediana estimada en Vigo fue de
3,8 MHz** la
semana pasada: de 3,2 MHz de madrugada a 7,2 MHz hacia las
12 UTC. El pico de la
capa F2 estuvo de mediana a 259 km.

![foF2 por hora](fof2_arenosillo.png)

| Trayecto | sec φ | 80 m abierta | 40 m abierta | MUF (mín.–máx.) |
|---|---:|---|---|---|
| NVIS (Galicia, < 200 km) | 1,00 | 08–18 UTC | cerrada | 3,2–7,2 MHz |
| Vigo – Madrid (~460 km) | 1,33 | todo el día | 09–17 UTC | 4,2–10,5 MHz |
| Vigo – Barcelona (~900 km) | 1,92 | 18–09 UTC · _absorción: 09–18 UTC_ | 08–18 UTC | 5,9–15,9 MHz |

**A 3 000 km** (un salto de F2, p. ej. Canarias–Escandinavia): la **MUF(3000)F2 medida** fue de
10,7 a 26,2 MHz (máxima hacia las 12 UTC).
20m: 08–18 UTC · 17m: 08–17 UTC · 15m: 09–16 UTC · 12m: cerrada · 10m: cerrada.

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

El jue 24/12, en Vigo amanece a las **08:01 UTC** y anochece a las **17:07 UTC**.
Durante el crepúsculo la absorción de la capa D desaparece antes de que se deshaga la capa F: es
el momento de buscar DX en 160, 80 y 40 m a lo largo del terminador.

| Destino | Orto DX | Ocaso DX | Terminador común (±45 min) | Noche en los dos extremos |
|---|---|---|---|---|
| Norteamérica este (Nueva York) | 12:17 | 21:33 | — | 21:32–08:01 |
| Caribe (Santo Domingo) | 11:08 | 22:10 | — | 22:09–08:01 |
| Sudamérica (Buenos Aires) | 08:38 | 23:07 | 07:53–08:46 UTC (orto Vigo / orto DX) | 23:07–08:01 |
| Japón (Tokio) | 21:48 | 07:32 | 07:16–08:17 UTC (orto Vigo / ocaso DX) | 17:07–21:48 |
| Oceanía (Sídney) | 18:42 | 09:06 | 08:21–08:46 UTC (orto Vigo / ocaso DX) | 17:07–18:42 |
| Sudáfrica (Johannesburgo) | 03:13 | 17:00 | 16:22–17:45 UTC (ocaso Vigo / ocaso DX) | 17:06–03:13 |

_El «terminador común» es la línea gris propiamente dicha (amanecer o anochecer a la vez en los dos
extremos). La «noche en los dos extremos» es la ventana para 160 y 80 m, y a menudo para 40 m._

## 4. Agenda y efemérides

### Concursos del fin de semana

| Concurso | Empieza (UTC) | Termina (UTC) | Horas |
|---|---|---|---:|
| [K1USN Slow Speed Test](https://www.contestcalendar.com/weeklycontdetails.php?ref=003hebyh) | vie 25/12 20:00 | vie 25/12 21:00 | 1 |
| [DARC Christmas Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h5qya) | sáb 26/12 08:30 | sáb 26/12 10:59 | 2 |
| [Stew Perry Topband Challenge](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h7oe7) | sáb 26/12 15:00 | dom 27/12 15:00 | 24 |
| [Original QRP Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h7191) | sáb 26/12 15:00 | dom 27/12 15:00 | 24 |
| [RAC Winter Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003dhxkt) | dom 27/12 00:00 | dom 27/12 23:59 | 24 |
| [RAEM Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h7goh) | dom 27/12 00:00 | dom 27/12 11:59 | 12 |

### Lluvias de meteoros (meteor scatter en 6 m y 2 m)

- **Úrsidas** — máximo mar 22/12 (dentro de 1 días), THZ ≈ 10 · _activa esta semana_.
- **Cuadrántidas** — máximo dom 3/1 (dentro de 13 días), THZ ≈ 110 · máximo corto (~6 h).

_Consejo: el meteor scatter funciona mejor al amanecer local, cuando la Tierra «barre» los
meteoros de frente. Modos: MSK144 (6 m/2 m) con WSJT-X._

### Pases de satélites desde Vigo

Los mejores pases (elevación máxima ≥ 30°) de cada satélite:

| Satélite | Día | AOS (UTC) | LOS (UTC) | Hora local | Elev. máx. | Min |
|---|---|---|---|---|---:|---:|
| ISS | lun 21/12 | 09:36 | 09:47 | 10:36 | 83° | 11 |
| AO-27 | mar 22/12 | 11:07 | 11:22 | 12:07 | 87° | 15 |
| AO-7 | mar 22/12 | 18:32 | 18:55 | 19:32 | 80° | 22 |
| RS-44 | mar 22/12 | 19:57 | 20:18 | 20:57 | 78° | 21 |
| ISS | mié 23/12 | 03:07 | 03:18 | 04:07 | 84° | 11 |
| AO-123 | mié 23/12 | 08:48 | 08:59 | 09:48 | 78° | 11 |
| SO-50 | mié 23/12 | 13:17 | 13:31 | 14:17 | 67° | 14 |
| AO-123 | mié 23/12 | 21:42 | 21:53 | 22:42 | 82° | 11 |
| RS-44 | jue 24/12 | 09:00 | 09:20 | 10:00 | 82° | 20 |
| AO-7 | jue 24/12 | 18:25 | 18:47 | 19:25 | 87° | 22 |
| FO-29 | jue 24/12 | 18:50 | 19:11 | 19:50 | 87° | 21 |
| AO-27 | vie 25/12 | 11:16 | 11:31 | 12:16 | 78° | 15 |
| FO-29 | sáb 26/12 | 05:53 | 06:10 | 06:53 | 83° | 18 |
| SO-50 | sáb 26/12 | 12:29 | 12:43 | 13:29 | 66° | 14 |
| AO-7 | sáb 26/12 | 18:18 | 18:40 | 19:18 | 86° | 22 |
| FO-29 | sáb 26/12 | 18:45 | 19:06 | 19:45 | 88° | 21 |
| RS-44 | sáb 26/12 | 19:39 | 20:00 | 20:39 | 86° | 21 |
| AO-123 | sáb 26/12 | 21:31 | 21:42 | 22:31 | 56° | 11 |
| AO-27 | sáb 26/12 | 22:04 | 22:19 | 23:04 | 88° | 15 |
| ISS | dom 27/12 | 01:31 | 01:42 | 02:31 | 89° | 11 |
| SO-50 | dom 27/12 | 21:14 | 21:27 | 22:14 | 65° | 13 |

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

<sub>Borrador generado automáticamente el 2026-12-21 15:40 UTC por el script del radioclub
EA1RKV. Las secciones sin datos indican que la fuente no respondió esta semana.</sub>
