<img src="screenshots/icon.png" alt="" width="96" align="left">

# Microspace

[English](README.md) · **Español**

**Mira qué llena los discos de tu Mac y libera espacio sin riesgos, desde la barra de menús.**
Gratis, sin anuncios y sin suscripciones.

![Microspace en modo oscuro y claro](screenshots/panel-es.png)

## Instalar

Requisitos: **macOS 13 o posterior**, en Apple Silicon o Intel. Las funciones de Apple
Intelligence necesitan macOS 26 con Apple Intelligence activada.

**Con Homebrew (recomendado)**

```bash
brew install --cask NightSpec/tap/microspace
```

**Descarga directa:** baja `Microspace-x.y.dmg` de la [última versión](../../releases/latest),
ábrelo y arrastra **Microspace** a *Aplicaciones*.

### La primera vez

1. **Ábrela.** macOS dirá que no puede verificar al desarrollador (ver
   [por qué](#por-qué-macos-avisa-al-abrirla)). Ve a **Ajustes del Sistema → Privacidad y
   seguridad** y pulsa **Abrir igualmente**, hacia el final (Homebrew también lo indica). Atajo a
   esa pantalla: `open "x-apple.systempreferences:com.apple.settings.PrivacySecurity.extension"`

   ![Privacidad y seguridad: Abrir igualmente](screenshots/open-anyway-es.png)
2. **Dale acceso total al disco** (recomendado). Sin él, macOS oculta a Microspace el Correo,
   Safari, la Papelera y los datos de otras apps, y las cifras salen cortas. Pulsa **Dar acceso
   total al disco** en Microspace, o ve a **Ajustes del Sistema → Privacidad y seguridad → Acceso
   total al disco** y activa Microspace. Atajo:
   `open "x-apple.systempreferences:com.apple.preference.security?Privacy_AllFiles"`

   ![Privacidad y seguridad: Acceso total al disco](screenshots/full-disk-access-es.png)

Microspace analiza al abrirse. No se borra nada hasta que confirmes una lista.

> [!NOTE]
> **Este aviso desaparecerá.** En el futuro Microspace pasará a una licencia oficial de Apple
> Developer, firmada y notarizada por Apple. Ahora mismo el proyecto no tiene el apoyo suficiente
> para costearla ([más](#por-qué-macos-avisa-al-abrirla)).

> [!WARNING]
> **Úsala bajo tu propia responsabilidad.** Microspace borra los archivos que tú eliges. Por
> defecto todo va a la Papelera y cada borrado muestra antes la lista completa (ver
> [Seguridad](#seguridad)), pero solo se ha probado en los Mac de [Probado en](#probado-en). Se
> ofrece **tal cual, sin garantía de ningún tipo**: el autor no se hace responsable de pérdidas de
> datos ni daños derivados de su uso. Ten copias de seguridad (Time Machine) y, si dudas, deja las
> cosas en la Papelera.

## Qué hace

- **Cuánto espacio te queda**, siempre en la barra de menús, del disco de arranque y de cada
  disco, imagen de disco y unidad de red conectada.
- **Libera espacio** en los sitios que se llenan solos: Xcode, simuladores, dependencias de
  proyectos, modelos de IA, npm, pnpm, Gradle, Cargo, cachés de apps, registros, instaladores en
  Descargas… Cada uno dice qué es y si es seguro.
- **Qué ocupa el disco**: macOS, apps, tu carpeta, otros usuarios, datos del sistema y lo que
  queda sin identificar. Pulsa cualquier parte para explorarla carpeta a carpeta.
- **Análisis a fondo de una carpeta**: tipos de archivo, archivos grandes que no abres desde hace
  más de un año y duplicados exactos.
- **La Papelera de todos tus discos**: de dónde viene cada cosa, recupérala o borra solo lo que
  elijas.
- **Apple Intelligence en tu Mac** (macOS 26): deja el ratón sobre cualquier archivo o carpeta y te
  dice qué es; además, un resumen de una carpeta y una revisión de la Papelera. Solo en el propio Mac.
- **Historial** de lo que has liberado, lo que vuelve a llenarse una y otra vez y avisos opcionales
  de poco espacio y de Papelera grande.
- Español e inglés, modo claro y oscuro, abrir al iniciar sesión.

![Ventana de Microspace: resumen](screenshots/window-es-dark.png)

## Seguridad

Microspace está hecha para que **nada se vaya sin que lo veas antes**:

- Por defecto todo va a la **Papelera**. Eliminar definitivamente es una acción aparte: hay que
  marcar la casilla «Entiendo que no se puede recuperar» y **Cancelar** es siempre el botón por
  defecto.
- Cada confirmación **muestra todos los elementos** y solo se quita lo que muestra. Si un archivo
  cambia después de analizarlo, no se toca hasta que lo vuelvas a analizar.
- **Nunca borra** una carpeta que contenga algo protegido (una fototeca, la propia app, otro
  disco) y nunca muestra datos propios de macOS, actualizaciones en curso ni software de
  seguridad. Al medir, nunca sigue enlaces ni pasa a otro disco.
- Las **carpetas bloqueadas** se miden pero nunca se borran.
- De cada grupo de **duplicados siempre queda una copia**, comprobada byte a byte justo antes de
  borrar.
- Los simuladores los borra el propio comando de Xcode (`simctl`), nunca borrando sus carpetas a
  mano.
- **Recuperar** devuelve un archivo solo al sitio exacto del que lo movió Microspace y nunca
  sobrescribe nada.
- Lo que dice Apple Intelligence **nunca marca** nada ni hace que algo sea más fácil de borrar.

<img src="screenshots/confirm-es-dark.png" alt="Confirmación antes de eliminar definitivamente" width="480">

## Más de cerca

### Liberar espacio

Elige qué se va y mira el total. Lo marcado como **seguro** se vuelve a crear solo; lo que hay que
**revisar** nunca se marca por ti.

<img src="screenshots/cleanup-es-dark.png" alt="Liberar espacio" width="720">

Los simuladores tienen su propio botón y su aviso, porque Xcode los borra para siempre:

<img src="screenshots/simulators-es-dark.png" alt="Simuladores borrados con simctl" width="720">

Si algo **no se puede quitar**, Microspace dice por qué y qué hacer: acceso total al disco,
desbloquearlo en el Finder o tu contraseña de administrador para archivos de tu carpeta que son de
root (verás otra vez la lista completa).

<img src="screenshots/problems-es-dark.png" alt="Elementos que no se pudieron quitar, con qué hacer" width="720">

### Progreso en vivo

Una barra por regla, parte y carpeta mientras se miden, y borrados que puedes seguir desde la
barra de menús.

<img src="screenshots/scanning-es-dark.png" alt="Progreso en vivo durante el análisis" width="720">

<img src="screenshots/tasks-es-dark.png" alt="Borrados en curso en el panel de la barra de menús" width="300">

### Explorar

Cualquier carpeta, ordenada por tamaño, con Vista rápida, Finder y Terminal. Microspace sabe qué
es cada cosa (datos de apps, cachés, compilaciones, entornos de Python, herramientas de IA y sus
modelos…), marca una suposición con «Puede que sea» y muestra exactamente dónde no tiene acceso y
por qué. Las carpetas de otros usuarios y del sistema se pueden medir con tu contraseña de
administrador (solo lectura).

<img src="screenshots/explore-es-dark.png" alt="Explorar una carpeta" width="720">

### Qué es cada cosa

Deja el ratón sobre un archivo, una carpeta o un grupo de limpieza y sale una ficha justo debajo,
sin pulsar nada: Apple Intelligence te dice qué es, si se vuelve a crear solo y qué riesgo tiene
borrarlo. Se prepara en tu Mac y no marca nada por ti. Puedes desactivarla en *Ajustes*.

<img src="screenshots/card-es-dark.png" alt="Ficha de un instalador, explicado por Apple Intelligence" width="300">

### Análisis a fondo de una carpeta

Qué tipos de archivo la llenan, archivos grandes que no abres desde hace más de un año y
duplicados exactos comparados byte a byte en tu Mac. Tú eliges qué se va.

<img src="screenshots/kinds-es-dark.png" alt="Qué tipos de archivo llenan una carpeta" width="720">

<p>
  <img src="screenshots/forgotten-es-dark.png" alt="Archivos grandes sin abrir desde hace más de un año" width="420">
  <img src="screenshots/copies-es-dark.png" alt="Duplicados exactos" width="420">
</p>

### La Papelera

Qué hay en la de cada disco, cuánto ocupa, de dónde viene cada cosa y desde cuándo. Recupera lo
que movió Microspace, borra una selección, borra solo lo que movió Microspace o vacíala entera.

<img src="screenshots/trash-es-dark.png" alt="La Papelera, con una revisión de Apple Intelligence" width="720">

### Discos

<img src="screenshots/disks-es-dark.png" alt="Discos" width="720">

### Historial

Lo que has liberado (solo lo que se borró de verdad; lo que fue a la Papelera se muestra aparte),
lo que vuelve cada pocas semanas y una exportación a CSV.

<img src="screenshots/history-es-dark.png" alt="Historial y patrones" width="720">

### Ajustes

<img src="screenshots/settings-es-dark.png" alt="Ajustes" width="720">

## Probado en

| Mac | Chip | macOS | Estado |
|---|---|---|---|
| Mac Studio (2023) · `Mac14,13` | M2 Max | 27.2 | ✅ Probado |
| MacBook Air 15" (M4, 2025) · `Mac16,13` | M4 | 26.6 | ✅ Probado |
| Otros Mac con Apple Silicon (M1–M5) | — | 13 o posterior | ⚠️ Sin probar |
| Mac con Intel | — | 13 o posterior | ⚠️ Sin probar (la app también funciona en Intel) |

**¿La has probado en otro Mac?** Cuéntanoslo en [Issues](../../issues) con el modelo, el chip y la
versión de macOS, y lo añado a la tabla.

## Actualizar

**Microspace se actualiza sola.** Cuando sale una versión nueva la descarga, comprueba que está
firmada por nosotros (si no, la rechaza), sustituye la app y la vuelve a abrir en unos segundos.
Si desactivas **Instalarlas automáticamente** en *Ajustes → Actualizaciones*, lo haces tú con el
botón del aviso.

La app lo mira al abrirse y cada 15 minutos. Puedes desactivarlo con **Buscar actualizaciones
automáticamente** y buscar a mano cuando quieras con **Buscar ahora**.

Con Homebrew:

```bash
brew trust NightSpec/tap
brew upgrade --cask microspace
```

`brew trust` hace falta una vez en cada Mac: Homebrew 7 no actualiza apps de taps en los que no
confías. O descarga el nuevo `.dmg` y vuelve a arrastrar Microspace a *Aplicaciones*.

## Desinstalar

1. Cierra Microspace (el botón de apagado arriba del panel, o ⌘Q). Lo que movió a la Papelera sigue ahí hasta que la vacíes.
2. `brew uninstall --cask microspace`, o arrastra Microspace a la Papelera.
3. Opcional, para borrar también su historial y sus ajustes:

   ```bash
   rm -rf ~/Library/Application\ Support/Microspace
   defaults delete com.microspace.app
   ```

## Por qué macOS avisa al abrirla

Microspace es un proyecto personal y gratuito. Por ahora está firmada con un certificado propio y
**no está notarizada por Apple**, porque eso requiere la cuenta de pago de Apple Developer. Por eso
macOS pide «Abrir igualmente» la primera vez.

**El plan:** en el futuro cambiaremos a una **licencia oficial de Apple Developer** para firmar y
notarizar la app, de modo que se abra sin avisos. Ahora mismo Microspace no tiene el apoyo
suficiente para pagarla; a medida que crezca, será lo primero a lo que se destine, junto con
nuevas mejoras. Si quieres ayudar a que eso pase, mira [Apoyar](#apoyar).

## Privacidad

Microspace **no recoge datos de uso** y no envía nada sobre tus archivos a ninguna parte. Todo se
mide en tu Mac. Solo se conecta a internet para esto:

- **Comprobar en este repositorio si hay una versión nueva** (al abrir la app y cada 15 minutos) y,
  si la hay, descargarla de la versión publicada aquí. No envía nada sobre ti ni sobre tu Mac.
  Puedes desactivarlo en *Ajustes → Actualizaciones*.
- **Leer la lista de versiones retiradas** (`blocked-versions.json` en este repositorio) al abrir
  la app, su panel o su ventana, aunque desactives la búsqueda de actualizaciones (desde la versión 0.3.0). Si tu
  versión tiene un fallo grave y se ha retirado, Microspace deja de analizar y borrar y solo ofrece actualizar. No
  envía nada sobre ti ni sobre tu Mac.
- **Informes de errores, solo si aceptas** (desde la versión 0.2.0). Microspace pregunta una vez,
  después de su primer análisis; están desactivados por defecto y puedes cambiarlo cuando quieras
  con **Enviar informes de errores** en *Ajustes* o abajo del panel.

### Informes de errores y Sentry

Usamos [Sentry](https://sentry.io), un servicio para encontrar errores, para saber cuándo
Microspace falla en el Mac de alguien y arreglarlo. Los informes se guardan en servidores de
Sentry en la UE y solo los vemos nosotros. Contienen **solo datos del error**, nada sobre ti ni
sobre tus discos:

| Se envía | Nunca se envía |
|---|---|
| Qué falló: un cierre inesperado (su informe, sin tu carpeta de usuario), el tipo de elemento que no se pudo quitar y cuántos, un borrado como administrador que falló, una pregunta a Apple Intelligence sin respuesta. Y **una sola vez por Mac**, que Microspace funciona en él (con si tiene acceso total al disco y Apple Intelligence) | Tu nombre, tu correo ni tu nombre de usuario |
| Las versiones de Microspace y de macOS, y cómo se instaló Microspace (Homebrew o imagen de disco) | Tu dirección IP ni tu ubicación (Sentry está configurado para no guardarlas) |
| El modelo de Mac y su chip (p. ej. `Mac16,13`, M4) y el idioma de la app | El número de serie ni ningún identificador de tu Mac o tuyo |
| | Rutas, nombres de archivos o carpetas, tamaños ni nada de lo que hay en tus discos |

Sin estadísticas de uso ni seguimiento: aparte de esos avisos de «funciona en este Mac», si nada
falla, no se envía nada. Como mucho 20 informes al día, y el mismo problema una vez al día.

### Reportar un problema

¿Algo no funciona? Pulsa **Reportar un problema** en *Ajustes* o abajo del panel y cuéntanos qué
ha pasado. Nos llega a través de Sentry con los mismos datos del Mac que un informe de errores, y
tu correo solo si lo escribes (para poder responderte). No necesitas cuenta de GitHub ni tener
activados los informes de errores: solo se envía cuando pulsas **Enviar**. Si prefieres un aviso
público, **Abrir en GitHub** te deja rellenada una nueva
[incidencia](https://github.com/NightSpec/microspace-app/issues).

**Apple Intelligence** funciona en tu Mac, cuando dejas el ratón sobre algo o se lo pides. Recibe nombres, tipos,
tamaños, fechas, la carpeta de la que vino cada cosa (escrita con `~`) y tus propios hábitos
contados en este Mac, nunca el contenido de los archivos. Las respuestas se guardan solo en este
Mac.

Tu **historial** y lo que Microspace aprende de él se quedan en tu Mac
(`~/Library/Application Support/Microspace`). Sin cuenta y sin rastreo.

## Apoyar

Si te resulta útil, puedes [invitarme a un café en Ko-fi](https://ko-fi.com/francocores) ♥
Cada aportación acerca la versión firmada y notarizada.

## Más de NightSpec

Microspace está hecha por **NightSpec**. Web: [nightspec.dev](https://nightspec.dev) · más apps:
[github.com/NightSpec](https://github.com/NightSpec). Las dos están también en el panel y en
Ajustes.

## Condiciones de uso

- Microspace es **gratis** pero **no es de código abierto**: el código no es público. Este
  repositorio solo contiene las descargas.
- Puedes usarla en todos los Mac que quieras. No está permitido venderla ni distribuir versiones
  modificadas.
- Se ofrece **tal cual, sin garantía**, y la usas bajo tu propia responsabilidad (ver el aviso de
  arriba).
- Microspace no está afiliada ni respaldada por Apple. Mac, macOS, Apple Silicon y Apple
  Intelligence son marcas de Apple Inc.
