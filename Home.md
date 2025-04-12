# 📘 Wiki - adn_handling-vehicles

## 🧭 Índice

1. [Instalación](#instalación)
2. [Uso del Editor](#uso-del-editor)
3. [Campos de Handling Soportados](#campos-de-handling-soportados)
4. [Estadísticas de Rendimiento](#estadísticas-de-rendimiento)
5. [Exportación del Handling](#exportación-del-handling)
6. [Compatibilidad y Requisitos](#compatibilidad-y-requisitos)
7. [Soporte](#soporte)

---

## 📥 Instalación

1. Coloca la carpeta `adn_handling-vehicles` en tu directorio `resources` del servidor.
2. Añade en tu archivo `server.cfg`:

```plaintext
ensure adn_handling-vehicles
```

---

## 🛠️ Uso del Editor

1. Entra a un vehículo.
2. Presiona la tecla **Alt Izquierdo** (o cambia la tecla en ajustes de FiveM).
3. Verás un menú con todos los campos del handling editables.
4. Haz clic en cualquier valor, modifica y observa cómo se actualiza en tiempo real.

---

## ⚙️ Campos de Handling Soportados

Puedes editar en vivo más de 50 campos del archivo `handling.meta`, como:

- `fMass`, `fInitialDragCoeff`, `fDriveBiasFront`
- `fInitialDriveForce`, `fBrakeForce`, `fTractionCurveMax`
- `vecCentreOfMassOffset`, `vecInertiaMultiplier`
- `fSuspensionRaise`, `fHandBrakeForce`, `fEngineDamageMult`
- ¡Y muchos más!

Consulta `cl_config.lua` para la lista detallada con descripciones.

---

## 📊 Estadísticas de Rendimiento

En el menú verás:

- **Velocidad máxima** alcanzada (mph)
- **Aceleración máxima**
- **Desaceleración máxima**

Estas métricas se calculan automáticamente. Si chocas o caes, los valores pueden verse afectados. Usa **"Reset"** para reiniciarlas.

---

## 📝 Exportación del Handling

1. Haz clic en **"Copiar Handling"** en el menú.
2. El bloque XML se copiará automáticamente al portapapeles.
3. Pega ese contenido en el `handling.meta` del vehículo (solo reemplaza desde `<mass>` hasta `<monetaryvalue>`).

---

## ✅ Compatibilidad y Requisitos

- ✅ Compatible con **ESX**, **QBCore** o **standalone**
- ✅ Sin dependencias externas
- ✅ Totalmente cliente-side (`client_scripts`)

---

## 🆘 Soporte

📌 Script adaptado, parcheado y traducido por **Carri - ByLcarma**  
🔗 Discord: [https://discord.com/invite/HUZZDazJAm](https://discord.com/invite/HUZZDazJAm)  
👥 Proyecto: **ApexDev Network**