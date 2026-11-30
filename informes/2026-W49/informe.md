# Propagación HF/VHF desde Vigo · semana 2026-W49

**EA1RKV · Unión de Radioaficionados de Vigo-Val Miñor** · estación de referencia
Vigo (IN52PE) · semana analizada: 23 de noviembre de 2026 – 29 de noviembre de 2026 ·
previsión: lun 30/11 – dom 6/12

> Este informe combina **lo que dice la teoría** (índices solares, predicciones) con **lo que pasó
> de verdad** (spots reales desde Galicia). Todas las horas en UTC salvo que se indique lo contrario.

## 1. El Sol y el campo geomagnético

- **Flujo solar (SFI):** media **92**, máximo 102, mínimo 87 ·
  tendencia frente a la semana anterior: **a la baja (-16 %)** (media previa 109).
- **SSN efectivo aproximado:** ≈ **32** (SSN ≈ 1,14·SFI − 73,2) · número de manchas observado (media): 35.
- **Campo geomagnético:** 🟡 **inquieto** · Kp máximo **4,67** · Ap medio **8** (máx. 22) · 1 día(s) con Kp ≥ 4.
- **Fulguraciones:** ninguna de clase M o X. Sin apagones de radio por fulguraciones.

| Día | SFI | Manchas | Ap | Kp máx. | |
|---|---:|---:|---:|---:|:-:|
| lun 23/11 | 90 | 23 | 3 | 1,67 | 🟢 |
| mar 24/11 | 88 | 36 | 4 | 1,67 | 🟢 |
| mié 25/11 | 87 | 33 | 7 | 3,00 | 🟢 |
| jue 26/11 | 87 | 22 | 4 | 2,33 | 🟢 |
| vie 27/11 | 91 | 30 | 4 | 2,33 | 🟢 |
| sáb 28/11 | 101 | 48 | 22 | 4,67 | 🟡 |
| dom 29/11 | 102 | 52 | 11 | 3,67 | 🟢 |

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

**Próximos 3 días** (NOAA, la previsión más fiable; emitida el lun 30/11 12:30 UTC):

| Día | Kp máx. previsto | | Prob. apagón de radio R1–R2 | Prob. apagón fuerte (R3+) |
|---|---:|:-:|---:|---:|
| lun 30/11 | 2,00 | 🟢 | 5 % | 1 % |
| mar 1/12 | 1,67 | 🟢 | 5 % | 1 % |
| mié 2/12 | 1,67 | 🟢 | 5 % | 1 % |

_R1–R2 = fulguración M (apagón menor o moderado en la cara diurna); R3+ = fulguración X._

**Esta semana:** SFI entre 105 y 110, Ap máximo 25 y
Kp máximo 5 (🔴 tormenta geomagnética (G1)); días con Kp ≥ 4 previstos:
vie 4/12, sáb 5/12, dom 6/12.

![Previsión de NOAA a 27 días](prevision_27dias.png)

**Hasta el sáb 26/12:** SFI entre 95 y 120; posible
agitación geomagnética (Kp ≥ 4) el vie 4/12, sáb 5/12, dom 6/12, mié 16/12, vie 25/12, sáb 26/12.
_Esta previsión se basa en que el Sol gira sobre sí mismo cada ~27 días: las regiones activas y
los agujeros coronales que vimos hace una rotación suelen «volver a asomarse». Por eso acierta
bastante con las tendencias, pero no puede anticipar una fulguración concreta._

**A largo plazo:** NOAA prevé para mayo de 2027 un SFI medio mensual de
**116** (entre 103 y 127). Es decir, el ciclo 25 sigue
bajando: poco a poco, 10 m y 12 m abrirán menos días. **Ojo:** la media de los últimos
27 días (111) va **por debajo** del rango que NOAA preveía para este mes
(unos 123): el Sol se está apagando más
deprisa de lo esperado, y las bandas altas lo notarán.

## 2. Lo que pasó de verdad desde Galicia

Esta semana se registraron **687 684 spots**: 295 287 de WSPR con una
estación gallega en un extremo (6 estaciones en las cuadrículas IN52/IN53) y
392 397 de la Reverse Beacon Network en CW/RTTY con una estación del **distrito EA1** (el RBN
no da locator, así que no podemos separar Galicia de Asturias, Cantabria y Castilla y León).
Las bandas con más actividad fueron **80m** (184 370), **40m** (140 967), **20m** (117 213), **30m** (76 517), y la hora más movida, las **15 UTC**.

![Mapa de calor de spots por hora UTC y banda](heatmap_hora_banda.png)

_Cómo leerlo: cada casilla es una hora UTC en una banda; cuanto más oscura, más spots. Fíjate en
cómo las bandas altas (10–15 m) se «encienden» con el Sol y las bajas (40–80 m) de noche._

_La línea naranja es la **MUF(3000)F2 medida** por las ionosondas: por debajo de ella, la teoría dice
que la banda abre para un salto de 3 000 km. Si los spots siguen la línea, teoría y realidad coinciden._

### DX de la semana por banda

| Banda | Distancia | Estación gallega (WSPR) | Corresponsal | Locator | Continente | Cuándo | SNR |
|---|---:|---|---|---|---|---|---:|
| 160m | 8 364 km | EB1A | WA7LNW (oyó a Galicia) | DM37gd | Norteamérica | lun 23/11 07:48 UTC | -25 dB |
| 80m | 18 000 km | EB1A | VK7JJ (oyó a Galicia) | QE38lr | Oceanía | jue 26/11 08:12 UTC | -23 dB |
| 60m | 18 000 km | EB1A | VK7JJ (oyó a Galicia) | QE38lr | Oceanía | lun 23/11 07:52 UTC | -26 dB |
| 30m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | lun 23/11 07:26 UTC | -25 dB |
| 20m | 19 820 km | EB1A | ZL2005SWL (oyó a Galicia) | RE68mx | Oceanía | lun 23/11 07:40 UTC | -22 dB |

_Distancias de círculo máximo medidas desde IN52PE (WSPR)._

### Rutas por continente

Spots de WSPR (Galicia) y RBN (distrito EA1) juntos, por continente del corresponsal:

| Continente | Spots | 160m | 80m | 60m | 40m | 30m | 20m | 17m | 15m | 12m | 10m | 6m | 
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Europa | **526 124** | 43847 | 158858 | 19347 | 100046 | 67860 | 79847 | 2418 | 43428 | 46 | 10417 | 1 | 
| Norteamérica | **113 426** | 617 | 21277 | 6093 | 28912 | 5406 | 26275 | 781 | 17065 | 49 | 6951 | · | 
| África | **17 700** | 1749 | 3748 | 626 | 3048 | 1975 | 2634 | 161 | 2634 | 11 | 1112 | 2 | 
| Asia | **16 925** | 17 | 352 | · | 6150 | 28 | 4983 | 39 | 4262 | 9 | 1085 | · | 
| Sudamérica | **9 649** | 1 | 121 | · | 2029 | 61 | 2105 | 64 | 2967 | 9 | 2292 | · | 
| Oceanía | **3 846** | 2 | 14 | 14 | 782 | 1173 | 1369 | 37 | 412 | 1 | 42 | · | 
| Antártida | **14** | · | · | · | · | 14 | · | · | · | · | · | · | 

![Rutas desde Vigo por rumbo y distancia](rutas_continentes.png)

_Mapa centrado en Vigo: el ángulo es el rumbo al que apuntaría tu antena y la distancia al centro,
los kilómetros. Solo WSPR, porque el RBN no da locator: cada punto es un locator distinto
(1 025 en total) y la cifra entre paréntesis es cuántos hay de cada continente. Por eso no
coincide con los spots de la tabla, que suman todos los spots de WSPR y RBN._

### La ionosfera medida

Datos de las digisondas de **Roquetes (Ebro)** (40,8° N), **Dourbes** (50,1° N).
Solo usamos ionogramas con confianza de autoescalado ≥ 70 % y descartamos los valores
que se salen de lo que marcan sus vecinos (los errores típicos del escalado automático).

#### ¿Hubo esporádica E esta semana?

No: la foEs no pasó de 5,2 MHz en Roquetes (Ebro), 4,5 MHz en Dourbes.
Hace falta más de ~5,6 MHz para 10 m y más de ~10 MHz para 6 m. La esporádica E es sobre todo cosa de
mayo a agosto (y un repunte menor en diciembre).

#### Teoría frente a realidad

Comparamos, hora a hora, lo que dice la MUF(3000) medida con lo que se oyó de verdad a 2 000–4 000 km
(un salto de F2) en 20m. **Coinciden en el 67 %** de las
24 casillas hora × banda. En 5 la MUF decía «abierta» pero
no hubo spots (poca actividad WSPR en esa banda y hora, o absorción). En 3
hubo spots aunque la MUF típica no llegaba, sobre todo en 20m: días mejores
que la mediana o esporádica E. La línea naranja del mapa de calor muestra lo mismo de un vistazo.

#### Notas curiosas (Roquetes (Ebro))

- La capa F2 tuvo su pico a **223 km** de altura a mediodía y a 308 km de noche.
- La capa F1 apareció de día, con foF1 de hasta 4,5 MHz (12:40 UTC).
- **Spread-F:** se vio en 5 noche(s) (12 h en total). Son irregularidades de la capa F que en la radio se notan como *flutter* y ecos, sobre todo en 40–80 m de madrugada.

## 3. Previsión para la semana (lun 30/11 – dom 6/12)

### DX: fiabilidad prevista (VOACAP)

**En FT8** (el modo más usado, y el más parecido a los spots WSPR/RBN de la sección 2): bandas con
fiabilidad media ≥ 50 % por franja horaria (UTC), la mejor primero. En cursiva, la mejor banda
cuando ninguna llega al 50 % (apertura posible pero poco fiable):

| Destino | km | Rumbo | 00–04 | 04–08 | 08–12 | 12–16 | 16–20 | 20–24 | 
|---|---:|---:|---|---|---|---|---|---|
| Norteamérica este (Nueva York) | 5 307 | 291° | 80m, 40m, 30m | 80m, 40m, 30m | 40m, 30m, 80m | 20m, 17m, 30m | 20m, 30m, 17m | 40m, 80m, 30m | 
| Caribe (Santo Domingo) | 6 288 | 265° | 40m, 80m, 30m | 40m, 80m, 30m | 40m, 30m | 17m, 15m, 20m | 20m, 17m, 30m | 40m, 30m | 
| Sudamérica (Buenos Aires) | 9 922 | 219° | 20m, 30m, 40m | 30m, 40m | 17m, 20m, 15m | 15m, 12m | 15m, 12m, 17m | 20m, 17m, 30m | 
| Japón (Tokio) | 10 780 | 25° | _30m (24 %)_ | — | _20m (32 %)_ | _30m (33 %)_ | 30m | 40m | 
| Oceanía (Sídney) | 18 035 | 69° | — | — | 12m | 15m, 12m | _20m (36 %)_ | — | 
| Sudáfrica (Johannesburgo) | 8 489 | 146° | 30m, 20m, 17m | _30m (36 %)_ | 15m, 12m | 12m, 10m, 15m | 15m, 12m, 17m | 20m, 30m, 17m | 

![Fiabilidad VOACAP por destino, banda y hora](voacap_fiabilidad.png)

**En CW** (a oído hace falta unos 14 dB más de señal que en FT8, así que se abren menos bandas):

| Destino | 00–04 | 04–08 | 08–12 | 12–16 | 16–20 | 20–24 | 
|---|---|---|---|---|---|---|
| Norteamérica este (Nueva York) | 40m, 80m | 40m, 80m | 40m | 20m, 17m | 20m, 30m, 17m | 40m, 30m | 
| Caribe (Santo Domingo) | 40m | 40m | _40m (48 %)_ | 17m, 15m | 20m | 40m, 30m | 
| Sudamérica (Buenos Aires) | 20m | _30m (45 %)_ | _17m (48 %)_ | 15m | _12m (45 %)_ | _20m (46 %)_ | 
| Japón (Tokio) | — | — | — | — | _30m (32 %)_ | — | 
| Oceanía (Sídney) | — | — | _12m (29 %)_ | _12m (29 %)_ | — | — | 
| Sudáfrica (Johannesburgo) | _20m (46 %)_ | — | _15m (44 %)_ | 12m, 10m | 15m, 12m | 17m, 20m | 

_Supuestos: 100 W, dipolos de media onda a media longitud de onda de altura en los dos extremos,
ángulo de salida mínimo de 3° y ruido residencial. SSN usado: **50** (SSN efectivo del SFI previsto (108)).
En SSB hacen falta ~30 dB más que en FT8. VOACAP describe el promedio mensual: un día concreto puede
ir mucho mejor o peor._

### NVIS y contactos regionales (80 y 40 m)

Combinando Roquetes (Ebro), Dourbes y llevándolas a la latitud y la hora local de Vigo
(El Arenosillo sola, 5° más al sur, resulta algo optimista), la **foF2 mediana estimada en Vigo fue de
3,5 MHz** la
semana pasada: de 3,0 MHz de madrugada a 8,3 MHz hacia las
11 UTC. El pico de la
capa F2 estuvo de mediana a 255 km.

![foF2 por hora](fof2_arenosillo.png)

| Trayecto | sec φ | 80 m abierta | 40 m abierta | MUF (mín.–máx.) |
|---|---:|---|---|---|
| NVIS (Galicia, < 200 km) | 1,00 | 07–18 UTC | 11–13 UTC | 3,0–8,3 MHz |
| Vigo – Madrid (~460 km) | 1,34 | 21–19 UTC | 08–17 UTC | 3,9–11,9 MHz |
| Vigo – Barcelona (~900 km) | 1,94 | 19–10, 16–17 UTC · _absorción: 10–16, 17–19 UTC_ | 07–18 UTC | 5,6–17,9 MHz |

**A 3 000 km** (un salto de F2, p. ej. Canarias–Escandinavia): la **MUF(3000)F2 medida** fue de
9,9 a 29,9 MHz (máxima hacia las 11 UTC).
20m: 08–18 UTC · 17m: 08–17 UTC · 15m: 08–17 UTC · 12m: 10–13 UTC · 10m: cerrada.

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

El jue 3/12, en Vigo amanece a las **07:45 UTC** y anochece a las **17:03 UTC**.
Durante el crepúsculo la absorción de la capa D desaparece antes de que se deshaga la capa F: es
el momento de buscar DX en 160, 80 y 40 m a lo largo del terminador.

| Destino | Orto DX | Ocaso DX | Terminador común (±45 min) | Noche en los dos extremos |
|---|---|---|---|---|
| Norteamérica este (Nueva York) | 12:02 | 21:28 | — | 21:29–07:45 |
| Caribe (Santo Domingo) | 10:56 | 22:02 | — | 22:01–07:45 |
| Sudamérica (Buenos Aires) | 08:33 | 22:53 | 07:48–08:30 UTC (orto Vigo / orto DX) | 22:52–07:45 |
| Japón (Tokio) | 21:33 | 07:27 | 07:00–08:12 UTC (orto Vigo / ocaso DX) | 17:03–21:34 |
| Oceanía (Sídney) | 18:37 | 08:52 | 08:07–08:30 UTC (orto Vigo / ocaso DX) | 17:03–18:37 |
| Sudáfrica (Johannesburgo) | 03:07 | 16:48 | 16:18–17:33 UTC (ocaso Vigo / ocaso DX) | 17:03–03:07 |

_El «terminador común» es la línea gris propiamente dicha (amanecer o anochecer a la vez en los dos
extremos). La «noche en los dos extremos» es la ventana para 160 y 80 m, y a menudo para 40 m._

## 4. Agenda y efemérides

### Concursos del fin de semana

| Concurso | Empieza (UTC) | Termina (UTC) | Horas |
|---|---|---|---:|
| [K1USN Slow Speed Test](https://www.contestcalendar.com/weeklycontdetails.php?ref=003hdot5) | vie 4/12 20:00 | vie 4/12 21:00 | 1 |
| [ARRL 160-Meter Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h53si) | vie 4/12 22:00 | dom 6/12 16:00 | 42 |
| [Kalbar Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h6m7y) | sáb 5/12 00:00 | dom 6/12 23:59 | 48 |
| [Wake-Up! QRP Sprint](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h3tkt) | sáb 5/12 06:00 | sáb 5/12 08:00 | 2 |
| [PRO CW Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h790a) | sáb 5/12 12:00 | dom 6/12 11:59 | 24 |
| [INORC Contest](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h66pr) | sáb 5/12 14:00 | dom 6/12 13:59 | 24 |
| [FT Challenge](https://www.contestcalendar.com/weeklycontdetails.php?ref=003h5z3i) | sáb 5/12 18:00 | dom 6/12 23:59 | 30 |

### Lluvias de meteoros (meteor scatter en 6 m y 2 m)

- **Leónidas** — máximo mar 17/11 (hace 13 días), THZ ≈ 15 · _activa esta semana_.
- **Gemínidas** — máximo lun 14/12 (dentro de 14 días), THZ ≈ 150 · la más intensa del año · _activa esta semana_.
- **Úrsidas** — máximo mar 22/12 (dentro de 22 días), THZ ≈ 10.

_Consejo: el meteor scatter funciona mejor al amanecer local, cuando la Tierra «barre» los
meteoros de frente. Modos: MSK144 (6 m/2 m) con WSJT-X._

### Pases de satélites desde Vigo

Los mejores pases (elevación máxima ≥ 30°) de cada satélite:

| Satélite | Día | AOS (UTC) | LOS (UTC) | Hora local | Elev. máx. | Min |
|---|---|---|---|---|---:|---:|
| ISS | lun 30/11 | 11:56 | 12:07 | 12:56 | 80° | 11 |
| RS-44 | lun 30/11 | 22:36 | 22:56 | 23:36 | 87° | 20 |
| AO-7 | mar 1/12 | 07:52 | 08:14 | 08:52 | 86° | 22 |
| AO-123 | mar 1/12 | 09:05 | 09:16 | 10:05 | 56° | 11 |
| RS-44 | mar 1/12 | 11:14 | 11:35 | 12:14 | 80° | 21 |
| FO-29 | mar 1/12 | 19:00 | 19:19 | 20:00 | 90° | 19 |
| AO-27 | mié 2/12 | 11:10 | 11:25 | 12:10 | 86° | 15 |
| SO-50 | mié 2/12 | 18:57 | 19:11 | 19:57 | 67° | 14 |
| AO-7 | jue 3/12 | 07:45 | 08:07 | 08:45 | 87° | 22 |
| FO-29 | jue 3/12 | 18:55 | 19:14 | 19:55 | 85° | 20 |
| AO-27 | jue 3/12 | 21:58 | 22:13 | 22:58 | 80° | 15 |
| SO-50 | vie 4/12 | 03:42 | 03:55 | 04:42 | 64° | 13 |
| AO-123 | vie 4/12 | 08:55 | 09:06 | 09:55 | 81° | 11 |
| ISS | vie 4/12 | 10:20 | 10:31 | 11:20 | 77° | 11 |
| AO-123 | vie 4/12 | 21:49 | 22:00 | 22:49 | 78° | 11 |
| FO-29 | sáb 5/12 | 05:58 | 06:14 | 06:58 | 90° | 16 |
| AO-7 | sáb 5/12 | 07:38 | 08:00 | 08:38 | 80° | 22 |
| RS-44 | sáb 5/12 | 10:56 | 11:17 | 11:56 | 88° | 21 |
| ISS | sáb 5/12 | 16:01 | 16:12 | 17:01 | 79° | 11 |
| SO-50 | sáb 5/12 | 18:08 | 18:22 | 19:08 | 67° | 14 |
| AO-27 | dom 6/12 | 22:08 | 22:23 | 23:08 | 85° | 15 |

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

<sub>Borrador generado automáticamente el 2026-11-30 19:26 UTC por el script del radioclub
EA1RKV. Las secciones sin datos indican que la fuente no respondió esta semana.</sub>
