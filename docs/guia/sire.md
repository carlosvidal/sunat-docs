# SIRE: conciliar tus ventas con SUNAT

Cada mes SUNAT arma una **propuesta del RVIE** (Registro de Ventas e Ingresos
Electrónico) con todos los comprobantes que recibió de tu empresa. El servicio la
descarga y la compara con lo que emitiste, para que sepas si falta algo antes de
cerrar el periodo.

Sirve para responder tres preguntas:

- ¿Llegó a SUNAT todo lo que emití?
- ¿Hay comprobantes en SUNAT que mi sistema no conoce?
- ¿Coinciden los importes?

::: warning Sólo lectura
El servicio **descarga y compara**. No acepta, no reemplaza ni registra
preliminares: esas operaciones tienen efecto legal sobre tu registro y se hacen
desde el portal SOL, con tu contador de por medio.
:::

## Requisitos

| Requisito | Detalle |
| --- | --- |
| Ambiente | **Producción**. El SIRE no tiene ambiente de pruebas; una empresa en `beta` recibe un `400`. |
| Credenciales de API SUNAT | El mismo `client_id` / `client_secret` de la guía de remisión, registrado en el portal SOL con acceso a `https://api-sire.sunat.gob.pe`. |
| Usuario SOL | El SIRE opera en tu nombre, así que además del `client_id` usa el usuario y la clave SOL que ya registraste con la empresa. |

Si tu empresa ya emite guías de remisión, no necesitas nada nuevo: son las mismas
credenciales.

## Cómo funciona

SUNAT no devuelve la propuesta al instante. El ciclo tiene tres pasos y puede
tardar varios minutos:

```
1. Solicitas la propuesta   →  SUNAT devuelve un ticket
2. Consultas el ticket      →  "en proceso"… hasta que termina
3. El archivo se descarga   →  ZIP con un TXT, que el servicio interpreta
```

### 1. Solicitar

```bash
curl -X POST $API/sire/rvie/202608/propuesta \
  -H "authorization: Bearer $TOKEN"
```

```json
{
  "periodo": "202608",
  "ticket": "20260000001234",
  "reutilizada": false,
  "seguimiento": "automatico"
}
```

El periodo va en formato `YYYYMM` y no puede ser posterior al mes en curso.

::: tip No pidas la misma propuesta dos veces
Si ya hay una solicitud en curso para ese periodo, el servicio te devuelve el
ticket anterior (`"reutilizada": true`) en vez de gastar cuota del API de SUNAT.
Pedirla otra vez no la acelera.
:::

### 2. Esperar

Con Redis configurado (`seguimiento: "automatico"`), el worker sigue el ticket
solo y te avisa por webhook. Si no, consulta tú:

```bash
curl $API/sire/rvie/tickets/20260000001234 \
  -H "authorization: Bearer $TOKEN"
```

```json
{ "estado": "PROCESANDO", "procesando": true, "desEstadoProceso": "En proceso" }
```

Cuando termina:

```json
{ "estado": "LISTO", "procesando": false, "cntRegistros": 412 }
```

Los eventos de webhook son `rvie.propuesta.lista` y `rvie.propuesta.error`.

### 3. Conciliar

```bash
curl $API/sire/rvie/202608/conciliacion \
  -H "authorization: Bearer $TOKEN"
```

```json
{
  "periodo": "202608",
  "ruc": "20000000001",
  "totales": {
    "en_sunat": 412,
    "en_sistema": 410,
    "coincidentes": 409,
    "solo_en_sunat": 3,
    "solo_en_sistema": 1,
    "diferencias": 1
  },
  "solo_en_sistema": [
    { "tipo_comprobante": "01", "serie": "F001", "correlativo": "288",
      "fecha_emision": "2026-08-14", "moneda": "PEN", "monto_total": 590.00 }
  ],
  "diferencias": [
    { "tipo_comprobante": "01", "serie": "F001", "correlativo": "125",
      "monto_sunat": 100.00, "monto_sistema": 100.01, "diferencia": -0.01,
      "moneda_sunat": "PEN", "moneda_sistema": "PEN" }
  ]
}
```

## Cómo leer el resultado

| Grupo | Qué significa | Qué hacer |
| --- | --- | --- |
| `solo_en_sunat` | SUNAT tiene el comprobante; este servicio no. | **Suele ser normal**: son los comprobantes que emitiste por otro canal (portal SOL, otro proveedor, otro sistema). Sólo preocupa si emites el 100 % aquí. |
| `solo_en_sistema` | Lo emitiste aquí y SUNAT lo aceptó, pero no aparece en la propuesta. | **Esto sí hay que revisar.** Puede ser un desfase de fechas o un comprobante que no llegó a registrarse. |
| `diferencias` | El mismo comprobante con distinto importe o moneda. | Revisa cuál es el correcto antes de cerrar el periodo. |

Detalles del emparejamiento:

- Sólo se comparan los comprobantes en estado `ACEPTADO` o
  `ACEPTADO_CON_OBSERVACIONES`. Los rechazados y los anulados no deberían estar en
  la propuesta, así que su ausencia no se reporta como falta.
- El relleno de ceros no importa: `00000123` y `123` son el mismo comprobante.
- Los **consolidados diarios** de boletas se emparejan por rango: si la propuesta
  trae una fila que cubre `B001-1` a `B001-50`, tus 50 boletas cuentan como
  coincidentes.
- Los importes se comparan con tolerancia de medio céntimo, así que una diferencia
  de `0.01` sí se reporta.

## Consultar lo descargado

```bash
# Registros de la propuesta, ya interpretados
curl $API/sire/rvie/202608/propuesta -H "authorization: Bearer $TOKEN"

# El ZIP original de SUNAT, sin procesar
curl $API/sire/rvie/202608/archivo -H "authorization: Bearer $TOKEN" -o rvie-202608.zip
```

Redescargar un periodo **reemplaza** sus registros: la propuesta más reciente es la
verdad de SUNAT, y mezclarla con la anterior dejaría comprobantes fantasma.

## Errores frecuentes

| Mensaje | Causa |
| --- | --- |
| `El SIRE no tiene ambiente de pruebas…` | La empresa está registrada en `beta`. Sólo funciona en producción. |
| `La empresa no tiene client_id/client_secret…` | Faltan las Credenciales de API SUNAT. Regístralas en el portal SOL. |
| `[1006] Formato de perTributario…` | El periodo no está en formato `YYYYMM`. |
| `[1007] El perTributario … no debe ser mayor a la fecha actual` | Pediste un periodo futuro. |
| `[0100] SUNAT rechazó las credenciales…` | El `client_id`/`client_secret` no tiene acceso al scope del SIRE, o cambió la clave SOL. |
