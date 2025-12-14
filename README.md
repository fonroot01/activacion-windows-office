# Guía de Activación - Windows y Office

Esta guía proporciona los pasos necesarios para activar Windows y Microsoft Office utilizando servidores KMS.

> **⚠️ Advertencia Legal**: Esta guía es solo para fines educativos. Asegúrate de tener licencias válidas para los productos que activas. El uso de claves genéricas KMS está destinado únicamente para activaciones empresariales legítimas.

---

## 🔷 Activación de Windows

### Requisitos Previos
- Ejecutar Command Prompt (CMD) como **Administrador**
- Conexión a Internet activa
- Windows 10/11 Pro o Enterprise

### Pasos de Activación

#### Paso 1: Eliminar clave de producto anterior
```cmd
slmgr.vbs -upk
```
**Descripción**: Desinstala la clave de producto actual del sistema.

#### Paso 2: Instalar nueva clave de producto
```cmd
slmgr /ipk W269N-WFGWX-YVC9B-4J6C9-T83GX
```
**Descripción**: Instala la clave genérica KMS para Windows 10/11 Pro.

#### Paso 3: Configurar servidor KMS
```cmd
slmgr /skms kms.digiboy.ir
```
**Descripción**: Establece el servidor KMS que se utilizará para la activación.

#### Paso 4: Activar Windows
```cmd
slmgr /ato
```
**Descripción**: Activa Windows contra el servidor KMS configurado.

### Verificación
Para verificar el estado de activación, ejecuta:
```cmd
slmgr /xpr
```

---

## 🔶 Activación de Microsoft Office

### Requisitos Previos
- Ejecutar Command Prompt (CMD) como **Administrador**
- Microsoft Office 2021 o 2019 instalado
- Conexión a Internet activa

### Pasos de Activación

#### Paso 1: Navegar al directorio de Office

**Para sistemas de 64 bits:**
```cmd
cd /d %ProgramFiles%\Microsoft Office\Office16
```

**Para sistemas de 32 bits en Windows 64 bits:**
```cmd
cd /d %ProgramFiles(x86)%\Microsoft Office\Office16
```

**Descripción**: Cambia al directorio donde se encuentra el script de activación de Office (ospp.vbs).

> **Nota**: `Office16` corresponde a Office 2016/2019/2021. Para Office 2013, usa `Office15`.

---

#### Paso 2: Instalar licencias KMS
```cmd
for /f %x in ('dir /b ..\root\Licenses16\ProPlus2021VL_KMS*.xrm-ms') do cscript ospp.vbs /inslic:"..\root\Licenses16\%x"
```

**Descripción**: Instala automáticamente todas las licencias de volumen (VL) necesarias para Office Professional Plus 2021.

---

#### Paso 3: Configurar y activar

**3.1. Configurar puerto KMS:**
```cmd
cscript ospp.vbs /setprt:1688
```

**3.2. Eliminar clave parcial anterior:**
```cmd
cscript ospp.vbs /unpkey:6F7TH >nul
```

**3.3. Instalar nueva clave de producto:**
```cmd
cscript ospp.vbs /inpkey:FXYTK-NJJ8C-GB6DW-3DYQT-6F7TH
```

**3.4. Configurar servidor KMS:**
```cmd
cscript ospp.vbs /sethst:e8.us.to
```

**3.5. Activar Office:**
```cmd
cscript ospp.vbs /act
```

---

### Verificación del Estado de Activación

Para verificar que Office está activado correctamente:
```cmd
cscript ospp.vbs /dstatus
```

Este comando mostrará el estado de licencia de todos los productos Office instalados.

---

## 🔧 Solución de Problemas

### Windows no se activa
- Verifica tu conexión a Internet
- Intenta con un servidor KMS alternativo: `kms8.msguides.com`
- Asegúrate de estar ejecutando CMD como Administrador

### Office no se activa
- Verifica que la versión de Office sea compatible con activación por volumen
- Asegúrate de estar en el directorio correcto (Office16)
- Intenta reiniciar el equipo después de los pasos

### Error "Script host no encontrado"
- Verifica que Windows Script Host no esté deshabilitado
- Ejecuta: `reg add "HKCU\Software\Microsoft\Windows Script Host\Settings" /v Enabled /t REG_DWORD /d 1 /f`

---

## 📋 Claves Genéricas KMS Adicionales

### Windows 10/11

| Edición | Clave |
|---------|-------|
| Pro | W269N-WFGWX-YVC9B-4J6C9-T83GX |
| Enterprise | NPPR9-FWDCX-D2C8J-H872K-2YT43 |
| Education | NW6C2-QMPVW-D7KKK-3GKT6-VCFB2 |

### Office 2021

| Edición | Clave |
|---------|-------|
| Professional Plus | FXYTK-NJJ8C-GB6DW-3DYQT-6F7TH |
| Standard | KDX7X-BNVR8-TXXGX-4Q7Y8-78VT3 |

---

## 📌 Notas Importantes

1. **Persistencia**: Las activaciones KMS son válidas por 180 días y se renuevan automáticamente si el equipo mantiene conexión con el servidor KMS.

2. **Firewall**: Asegúrate de que el puerto 1688 no esté bloqueado por el firewall.

3. **Legalidad**: Estas claves son genéricas proporcionadas por Microsoft para activaciones de volumen empresarial. Úsalas solo si tienes derecho legal a hacerlo.

4. **Versiones**: Esta guía es compatible con:
   - Windows 10/11 (Pro, Enterprise, Education)
   - Office 2019/2021 Professional Plus

---

## 🔗 Recursos Adicionales

- [Documentación oficial de SLMGR](https://docs.microsoft.com/en-us/windows-server/get-started/activation-slmgr-vbs-options)
- [Claves genéricas de Microsoft](https://docs.microsoft.com/en-us/windows-server/get-started/kms-client-activation-keys)

---

**Última actualización**: Diciembre 2025 - fonroot01
