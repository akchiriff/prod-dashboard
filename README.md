# Dashboard de Producción · Setup Guide

## Qué hace este dashboard

Muestra en tiempo real tres métricas de tu equipo, con colores tipo semáforo:

- **Días desde el último fallo en producción** → verde / amarillo / rojo según cercanía
- **Subidas a producción del mes** → progreso vs objetivo
- **Velocity del equipo** → puntos por sprint vs objetivo

Los datos se cargan desde un Google Sheet que vos controlás. Solo editás el sheet y el dashboard se actualiza solo.

---

## 1. Crear el Google Sheet

Creá un sheet nuevo en [sheets.google.com](https://sheets.google.com) con exactamente esta estructura (columna A = clave, columna B = valor):

| A (clave)           | B (valor)    |
|---------------------|--------------|
| ultimo_fallo        | 2025-03-10   |
| deploys_mes         | 14           |
| deploys_objetivo    | 20           |
| velocity            | 52           |
| velocity_objetivo   | 60           |

### Reglas importantes

- La columna A debe tener las claves **exactamente** como se muestran (minúsculas, con guión bajo).
- La fecha de `ultimo_fallo` debe estar en formato **YYYY-MM-DD** (ej: `2025-03-19`). Si usás otro formato, el dashboard no va a poder calcular los días.
- Los valores numéricos deben ser solo números, sin texto ni símbolos (no pongas `"14 deploys"`, solo `14`).

---

## 2. Publicar el sheet como CSV

1. Con el sheet abierto, ir a **Archivo → Compartir → Publicar en la web**
2. En el primer desplegable, elegir la hoja específica que tiene los datos (no "Todo el documento")
3. En el segundo desplegable, elegir **Valores separados por comas (.csv)**
4. Hacer clic en **Publicar** y confirmar
5. Copiar la URL que aparece — se ve así:

```
https://docs.google.com/spreadsheets/d/XXXXXXXXXX/pub?gid=0&single=true&output=csv
```

> ⚠️ Esta URL es de **solo lectura**. Cualquiera que la tenga puede ver los datos del sheet, pero no editarlo. Si los datos son sensibles, considerá poner solo números sin contexto.

---

## 3. Conectar el dashboard

1. Abrir el archivo `prod-dashboard.html` en el navegador
2. El panel de configuración se abre automáticamente la primera vez
3. Pegar la URL del paso anterior en el campo **"URL del CSV publicado"**
4. Hacer clic en **Conectar**

La URL queda guardada en el navegador (localStorage), así que no hay que volver a ingresarla.

---

## 4. Actualizar los datos

Solo hay que editar el sheet. El dashboard se recarga automáticamente **cada 5 minutos**.

Para forzar una actualización manual, hacer clic en el botón **↺ Actualizar** en la parte superior del dashboard.

### Ejemplo: registrar un nuevo fallo

1. Abrir el sheet
2. Cambiar el valor de `ultimo_fallo` a la fecha de hoy (ej: `2025-03-19`)
3. Guardar (automático en Google Sheets)
4. En el dashboard, esperar el ciclo de 5 min o hacer clic en ↺

---

## 5. Lógica de colores

### Días desde el fallo
| Días transcurridos | Color    |
|--------------------|----------|
| 0 (hoy)            | 🔴 Rojo  |
| 1 – 7 días         | 🟡 Amarillo |
| 8+ días            | 🟢 Verde |

### Subidas y Velocity (% vs objetivo)
| % del objetivo | Color    |
|----------------|----------|
| < 60%          | 🔴 Rojo  |
| 60% – 99%      | 🟡 Amarillo |
| 100% o más     | 🟢 Verde |

---

## Solución de problemas

**El dashboard muestra "Error al cargar"**
- Verificar que el sheet esté publicado (paso 2)
- Asegurarse de haber elegido el formato CSV, no HTML
- Probar abrir la URL del CSV directamente en el navegador — debería verse texto plano con comas

**Los datos no se actualizan**
- Google Sheets puede tardar hasta 5 minutos en reflejar cambios en la URL publicada
- Esperar un poco y volver a hacer clic en ↺

**La fecha no muestra los días correctos**
- Verificar que el formato sea exactamente `YYYY-MM-DD` (ej: `2025-03-19`, no `19/03/2025`)

---

## Archivos

| Archivo               | Descripción                        |
|-----------------------|------------------------------------|
| `prod-dashboard.html` | El dashboard, abrir en el navegador |
| `README.md`           | Esta guía                          |
