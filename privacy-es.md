---
layout: default
title: Política de Privacidad
permalink: /privacy-es/
---

# MedTime (İlaçVakti) — Política de Privacidad

**Última actualización:** 23 de diciembre de 2026

MedTime (İlaçVakti) es una aplicación móvil desarrollada por el Farmacéutico **Mehmet Tuğberk Özsoy**, diseñada para ayudar a los usuarios a hacer un seguimiento de sus medicamentos. Su privacidad es nuestra máxima prioridad; esta política explica de forma transparente qué datos se tratan y cómo.

Otros idiomas: [English](/ilacvakti-legal/privacy-en/) · [Türkçe](/ilacvakti-legal/privacy-tr/)

---

## 1. Datos que no se recopilan

MedTime **no** recopila identificadores personales (nombre, correo electrónico, teléfono, número de identificación, fecha de nacimiento, etc.) de los usuarios, no los envía a nuestros servidores y no los comparte con terceros. No se requiere la creación de una cuenta; la aplicación funciona de forma totalmente **anónima**.

Lista detallada de los datos que no se recopilan:
- ❌ Redes publicitarias, perfilado o seguimiento entre aplicaciones (para la medición de anuncios en la App Store, véase la Sección 5)
- ❌ Servicios de análisis de terceros (Google Analytics, Facebook Pixel, etc.)
- ❌ Datos de ubicación
- ❌ Contactos, calendario
- ❌ Almacenamiento de grabaciones de audio (el micrófono solo se activa para la entrada por voz opcional, véase 3.6)
- ❌ Creación de cuenta, correo electrónico, teléfono
- ❌ Los datos de Apple Salud **no salen** de su dispositivo (la sincronización opcional de lectura/escritura funciona en el dispositivo, ver 3.5)
- ❌ Su copia en iCloud y los datos compartidos en familia **no llegan** al desarrollador (permanecen en sus propias cuentas de iCloud, ver 2.1 y 2.2)

---

## 2. Almacenamiento local (datos conservados en su dispositivo)

La información que introduzca se almacena **en la memoria interna de su dispositivo**; el desarrollador no tiene ningún servidor que guarde estos datos:

- Nombres de medicamentos, dosis, horarios de los recordatorios
- Nombres de perfil (los nombres que usted proporcione) y foto de perfil opcional
- Información sobre el stock de medicamentos y fotos
- Historial de tratamiento, registros de tomas/omisiones
- Datos de rachas e insignias
- Informes y notas de salud añadidos manualmente
- Preferencias de tema, idioma, sonido de notificación y ajustes

Cuando elimina la aplicación, estos datos se borran de su dispositivo. Si la copia en iCloud está activada, su copia permanece en su propia cuenta de iCloud (ver 2.1).

### 2.1 Copia en iCloud (activada por defecto, se puede desactivar)

Si ha iniciado sesión en iCloud en su iPhone, la aplicación guarda una vez al día una copia de sus datos en **el área privada de su propia cuenta de iCloud** (base de datos privada de Apple CloudKit). Así, sus medicamentos y su historial vuelven cuando cambia de teléfono o reinstala la aplicación.

- La copia incluye medicamentos, perfiles, informes, mediciones, historial de dosis, insignias/rachas y ajustes de la aplicación. **Las fotos no se incluyen.** Las mediciones importadas de Apple Salud tampoco; Apple Salud las guarda por sí misma y la aplicación las vuelve a leer en un teléfono nuevo.
- La copia se guarda en los campos cifrados de extremo a extremo de Apple (valores cifrados de CloudKit); la clave está en su Llavero de iCloud. Las copias muy grandes (años de historial) se guardan como un archivo cifrado en iCloud; con la Protección de datos avanzada activada, este archivo también está cifrado de extremo a extremo.
- La copia nunca llega a los servidores del desarrollador; **el desarrollador no puede acceder a ella.** Utiliza su almacenamiento de iCloud.
- La lista de sus conexiones familiares (a quién sigue, quién ve sus dosis) se guarda de la misma forma, para que no se pierdan al cambiar de teléfono.
- Para desactivarla: en la aplicación, pestaña Perfil › Gestión de datos › Copia en iCloud. Para borrarla: Ajustes del iPhone › [su nombre] › iCloud › Gestionar almacenamiento de la cuenta › MedTime.

### 2.2 Compartir en familia (opcional)

Puede seguir los medicamentos de un ser querido desde su propio teléfono. Se empieza a compartir solo con **una acción expresa de ambas partes**: quien va a seguir envía un enlace de invitación; la persona seguida ve en su propio teléfono qué se compartirá y **toca «Aceptar».**

- **Se comparte:** los datos de las fichas de medicamentos del perfil compartido (como nombre, principio activo, dosis, horarios, instrucciones y nota del medicamento), las dosis tomadas o deshechas y cuándo se marcaron, el nombre y color del perfil, y la zona horaria del dispositivo.
- **Temperatura (permiso aparte):** si la persona seguida también lo permite (se pregunta en la pantalla de invitación o en la primera medición de temperatura del perfil compartido), también se comparten las mediciones de temperatura de los últimos 35 días y dónde se tomaron. Los valores se guardan en campos cifrados; quien sigue recibe un aviso silencioso con cada nueva medición. El permiso se retira desde la misma fila «… ve tus dosis»; entonces se borran las temperaturas compartidas.
- **No se comparte:** el Diario de medicación (notas de cómo se siente/efectos secundarios), mediciones de tensión y glucosa, fotos, prospectos ni otros perfiles.
- Los datos se transfieren mediante Apple iCloud (uso compartido de CloudKit) y se guardan **en la cuenta de iCloud de quien sigue**; los nombres y datos de los medicamentos están en campos cifrados de extremo a extremo. Si una dosis no se marca en el tiempo elegido, quien sigue recibe un aviso; esto se calcula en su dispositivo.
- **El desarrollador no puede acceder a estos datos**; no pasan por sus servidores.
- **Para detenerlo:** la persona seguida puede detenerlo en cualquier momento desde la tarjeta «Tu familia» de la pestaña Perfil («… ve tus dosis»), y quien sigue desde «Dejar de seguir» en la pantalla de la persona. Al dejar de seguir, los datos compartidos se borran de la cuenta de iCloud de quien sigue.
- Aceptar una invitación es gratis; seguir es una función Premium (con En familia de Apple basta la suscripción de un miembro).

---

## 3. Permisos

### 3.1 Notificaciones
El permiso de notificaciones se solicita para los recordatorios de medicamentos. Las notificaciones se programan **localmente en su dispositivo**; no interviene ninguna conexión a un servidor.

### 3.2 Cámara
El acceso a la cámara se solicita únicamente en la pantalla *"Añadir medicamento"*, para escanear códigos de barras/códigos QR de las cajas de medicamentos o para tomar fotos del medicamento. Las imágenes de la cámara no se envían a ningún servidor.

### 3.3 Fotos
El acceso opcional a la fototeca se solicita si desea añadir fotos de medicamentos o de perfil. Las fotos seleccionadas se copian únicamente a la carpeta interna de la aplicación en su dispositivo.

### 3.4 Búsqueda en la base de datos de medicamentos
Cuando escanea el código de barras/código QR de la caja de un medicamento o busca un medicamento por su nombre, solo se envía ese **código de barras/código de producto o el nombre del medicamento** a un servicio oficial de base de datos de medicamentos para obtener el nombre y los detalles del medicamento (prospecto, envase, fecha de caducidad, etc.). El servicio utilizado depende de la región de su dispositivo: **NosyAPI** (Turquía), la base de datos **openFDA de la FDA de EE. UU.** (Estados Unidos) o **AEMPS CIMA** (España). En esta consulta no se incluye ninguna información personal (su nombre, datos de perfil, datos de salud, fotos o imágenes de la cámara); únicamente se transmite el código escaneado o el término de búsqueda. Esta función es opcional; si no la utiliza, no se envía ningún dato.

Puede revocar los permisos en cualquier momento a través de *Ajustes &gt; MedTime* en iOS.

### 3.5 Apple Salud (HealthKit) — Sincronización opcional
Los usuarios Premium pueden activar opcionalmente la sincronización *Ajustes → Apple Salud*. Cuando está activa: (1) las mediciones de **presión arterial, glucosa, pulso y temperatura corporal** que introduce en la app, las **dosis de insulina** que marca y, si activó el seguimiento de la píldora, la **píldora anticonceptiva** que toma se **escriben** en Apple Salud; (2) las mediciones de **presión arterial, glucosa, pulso y temperatura corporal** que su tensiómetro, glucómetro, termómetro u otras apps escriben en Apple Salud se **leen** en su diario de mediciones de la app. Esta función es **totalmente opcional** y está **desactivada por defecto**.

- Los permisos de lectura y escritura se aprueban **por separado** y de forma explícita mediante la pantalla de permisos de iOS; solo se accede a los tipos de datos indicados (listas de medicamentos, pasos, sueño, etc. **no se leen**).
- Solo se escriben las mediciones de **su propio perfil**; los perfiles de familiares nunca se sincronizan.
- Los datos van directamente al almacén de Salud de su dispositivo; **no se envía nada a ningún servidor**. Apple cifra sus datos de Salud.
- Si elimina o edita una medición en la app, su copia escrita en Salud se actualiza/elimina en consecuencia.
- Puede revocar el acceso en cualquier momento en iOS *Ajustes → Salud → Acceso a datos y dispositivos → İlaçVakti*.
- Los datos de salud nunca se usan con fines publicitarios, de marketing o analíticos (conforme a la Regla 5.1.3 del App Store).

### 3.6 Micrófono y reconocimiento de voz — Opcional
Al tocar el icono del micrófono en la pantalla de mediciones puede introducir su tensión o su glucosa **hablando**. Esta función es **totalmente opcional**; el micrófono nunca se activa si no toca ese icono.

- Su voz se transcribe **en su dispositivo**; la aplicación **exige** el reconocimiento de voz en el dispositivo de iOS. **No se envía ningún audio a ningún servidor**: la función también funciona en modo avión.
- **No se conserva ninguna grabación.** Una vez transcrita su voz, los datos de audio no se guardan; solo los números reconocidos se escriben en los campos de la pantalla.
- El valor reconocido **no se guarda directamente**: se escribe en el campo y no se registra hasta que usted lo revisa y pulsa **Guardar**.
- El micrófono solo está activo en esta pantalla y solo cuando usted lo inicia; no hay escucha en segundo plano.
- Puede revocar el permiso en cualquier momento desde iOS *Ajustes &gt; MedTime*.

---

## 4. Informes de fallos (Sentry)

Para mejorar la estabilidad de la aplicación, se recopilan informes de fallos anónimos mediante el servicio **Sentry**.

**Datos recopilados:**
- Fecha y hora del fallo, modelo del dispositivo, versión de iOS, versión de la aplicación
- Mensaje de error y traza técnica de la pila (stack trace)
- Contexto técnico previo al fallo (p. ej., pantallas abiertas)

**Datos no recopilados:**
- Nombre de usuario, correo electrónico, dirección IP (`sendDefaultPii` desactivado)
- Capturas de pantalla, datos personales de medicación, datos de salud
- Fotos o contenido de informes

**Recuentos de uso anónimos:** Para mejorar la aplicación, el mismo servicio cuenta los pasos de configuración, el resultado de la pantalla Premium, si se siguen marcando dosis 7 y 30 días después de la configuración, qué botón se pulsa en algunas pantallas informativas y la respuesta predefinida que elija si le preguntamos una sola vez por qué desactivó la renovación de Premium (opcional). Estos registros no se vinculan a su identidad y no contienen nombres de medicamentos, dosis ni mediciones de salud.

Los datos de Sentry se utilizan exclusivamente para la mejora de la aplicación; **nunca** para fines de marketing o publicidad. Los datos de Sentry se conservan durante un máximo de **90 días**.

Política de privacidad de Sentry: <https://sentry.io/privacy/>

---

## 5. Suscripción Premium y RevenueCat

MedTime ofrece una **suscripción Premium** opcional:

| Plan | Precio | Funciones |
|---|---|---|
| Mensual | 3,99 € | Se renueva automáticamente |
| Anual | 29,99 € | Incluye una **prueba gratuita de 7 días**, se renueva automáticamente |
| De por vida | 49,99 € | **Pago único**: no es una suscripción y no se renueva |

> Los importes anteriores corresponden a la App Store de España. **Los precios varían según el país** (en Latinoamérica, por ejemplo, se facturan en dólares estadounidenses); la App Store muestra el importe exacto en su moneda local antes de completar la compra.

### Gestión de la suscripción
- Las suscripciones se renuevan automáticamente; el pago se cargará a su cuenta de iTunes si no se cancela al menos **24 horas** antes del final del período en curso.
- Cancelar: *Ajustes → Apple ID → Suscripciones* en iOS.
- **En familia (Family Sharing)** está habilitado: una suscripción puede compartirse con hasta 5 miembros de la familia.
- Los pagos son procesados por Apple; MedTime no tiene acceso a la información de la tarjeta.

### Acceso gratuito de por vida para usuarios anteriores
Los usuarios que instalaron la versión **2.0.1 (build 5) o anterior** reciben automáticamente acceso **Premium gratuito de por vida**. Esto se verifica de forma anónima en el dispositivo mediante el campo `originalApplicationVersion` del recibo de Apple.

### RevenueCat (validación de la suscripción)
El servicio **RevenueCat** se utiliza para validar el estado de la suscripción. A RevenueCat se envían un identificador anónimo (App User ID) derivado de su Apple ID y los datos del recibo de Apple. Su nombre, correo electrónico o información de contacto **no se comparten**.

Política de privacidad de RevenueCat: <https://www.revenuecat.com/privacy/>

### Medición Publicitaria (Apple Search Ads)
MedTime publica ocasionalmente anuncios en la App Store. Para medir qué anuncio le trajo a la aplicación, un *token de atribución* generado por Apple **en el momento de la instalación** se envía a RevenueCat, que consulta a Apple si la instalación procede de un anuncio.

- El token **no es su identificador publicitario (IDFA)** y no le identifica a usted ni a su dispositivo. Por ello no se muestra la pantalla de *Transparencia en el Seguimiento de Apps* de iOS: no se realiza ningún seguimiento entre aplicaciones.
- Apple devuelve únicamente información **a nivel de campaña**. Esa información **no se vincula** con su nombre, su perfil, sus medicamentos ni sus datos de salud.
- Se ejecuta **una sola vez, en la instalación**; después su uso de la aplicación no se rastrea con fines publicitarios.
- Su única finalidad es comprobar que el presupuesto publicitario se emplea bien; **no** se utiliza para dirigirle anuncios ni para vender datos.

### Condiciones de uso
Se aplica el EULA estándar de Apple: <https://www.apple.com/legal/internet-services/itunes/dev/stdeula/>

---

## 6. Compartición de datos

MedTime **no comparte los datos de los usuarios con ningún tercero, no los vende ni los utiliza con fines de marketing**. Las únicas excepciones son:

- Las búsquedas en la base de datos de medicamentos descritas en la Sección 3.4 (NosyAPI / openFDA de la FDA de EE. UU. / AEMPS CIMA): solo se transmite el código escaneado o el nombre del medicamento buscado; no contiene ningún dato personal.
- Los informes de fallos anónimos descritos en la Sección 4 (Sentry).
- Los datos anónimos de validación de la suscripción y el token de atribución publicitaria sin identificación descritos en la Sección 5 (RevenueCat + Apple).
- El uso compartido en familia descrito en la Sección 2.2, **iniciado y aprobado por usted** — solo con la persona a la que invitó o cuya invitación aceptó, mediante Apple iCloud.

---

## 7. Sus derechos en virtud del RGPD (usuarios de la UE)

Si reside en la UE, en virtud del Reglamento General de Protección de Datos (RGPD) tiene derecho a **acceder, rectificar, suprimir, oponerse al tratamiento y a la portabilidad de los datos**. Nuestras bases jurídicas son: la necesidad para la prestación del servicio (Artículo 6(1)(b)) y el interés legítimo para la notificación de errores (Artículo 6(1)(f)).

---

## 8. Sus derechos en virtud de la KVKK turca

En virtud del Artículo 11 de la Ley turca de Protección de Datos Personales (KVKK), usted tiene derechos que incluyen: saber si sus datos son tratados, solicitar información, solicitar la rectificación o supresión, conocer a los terceros a quienes se transfirieron los datos, oponerse a los resultados del tratamiento automatizado y reclamar una indemnización. Para ejercer estos derechos, póngase en contacto con <ilacvaktidestek@gmail.com>. Las solicitudes se responden en un plazo de **30 días**.

---

## 9. Privacidad de los menores

La aplicación tiene una clasificación de **4+**. No se recopilan datos a sabiendas de menores de 13 años. Si un progenitor utiliza la aplicación para añadir el perfil de un menor (miembro de la familia), los datos del perfil permanecen almacenados únicamente de forma local en el dispositivo.

---

## 10. Seguridad de los datos

Dado que sus datos se almacenan mayoritariamente en su dispositivo, están protegidos por el cifrado de hardware de iOS (Secure Enclave). La comunicación con los servicios de terceros está cifrada mediante HTTPS. Los datos de medicamentos de la copia en iCloud y del uso compartido en familia se guardan en campos cifrados de extremo a extremo de Apple CloudKit; nadie, ni siquiera el desarrollador, puede leerlos.

---

## 11. Cambios en esta política

Es posible que actualicemos esta política de vez en cuando. Los cambios significativos se anunciarán mediante una notificación dentro de la aplicación o en las notas de la versión. Por favor, revise periódicamente la fecha de *Última actualización*.

---

## 12. Contacto

Correo electrónico: <ilacvaktidestek@gmail.com>
