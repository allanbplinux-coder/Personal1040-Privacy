# Privacy Policy — Personal 1040 (Política de Privacidad)

**Effective Date / Fecha de vigencia:** January 1, 2027  
**Publisher / Publicador:** Bastidas Personal 1040  
**Application / Aplicación:** Personal 1040 (Windows 10/11 Desktop — Independent Software; Not Affiliated with the IRS)

---

## English Version

### 1. Summary — 100% Local & Offline Architecture
**Personal 1040** is an independent, 100% local, offline desktop application for personal preparation of U.S. Federal Form 1040 (2026) drafts (strictly capped at 3 personal profiles per installation; no e-file). **We do not collect, transmit, store on external servers, sell, or share any personal, financial, tax, biometric, or telemetry data.** The application enforces a strict Content Security Policy (`connect-src 'none'`) and contains no analytics SDKs, crash-reporting clouds, or advertising networks.

### 2. Data Stored Locally & Encryption Scope (Encrypted vs. Unencrypted Files)
All information you enter or attach remains exclusively on your own Windows computer inside your local user folder (`%LOCALAPPDATA%\TaxPrep2026\` — legacy local data folder — when installed, or `user_data\` in development mode):
- **Encrypted at Rest (AES-256-GCM + Windows DPAPI):**
  - Tax return profiles inside `taxprep.db` (legacy technical database filename: names, Social Security Numbers / ITINs, dates of birth, filing status, dependents, income, deductions, bank routing/account numbers, and per-profile Notes/TextoDocx drafts).
  - Attached tax PDFs and generated Form 1040 previews stored inside the local `vault\` folder.
  - The local master encryption key (`master.key.dpapi`) is bound to your current Windows user account via Windows DPAPI. Viewing vaulted PDFs, dropping files into the Vault, and generating Form 1040 / Waiver previews process data strictly in memory (RAM) with zero plaintext temporary files written to `%TEMP%`.
  - Optional local username/password app lock credentials are stored using salted `PBKDF2-HMAC-SHA256` password hashing. Because data is encrypted locally with DPAPI and never backed up to any server, the Developer cannot recover forgotten local passwords or encrypted databases if you reformat Windows or lose your Windows user profile.
- **Unencrypted User-Exported Files (Your Custody & Responsibility):**
  - Personal 1040 does **not** export unencrypted `.zip` database backups.
  - When you explicitly choose to **Save Complete Packet / Export PDF** or export a **TextoDocx `.docx` / `.pdf`**, those exported files are written **unencrypted** so you can print, review with a CPA, or archive them for your personal records.
  - Because exported Form 1040 PDFs contain sensitive personal information (including SSNs and bank details), you are solely responsible for securing, encrypting (e.g., Windows BitLocker), or securely deleting those exported files when no longer needed.

### 3. Local 1040 Guide Offline (RAM-Only)
The built-in Local 1040 Guide operates 100% offline using a local deterministic keyword/rule engine (`SQLite FTS5` + static 2026 IRS reference tables) with zero internet access and zero external LLM APIs. It never displays or writes your SSN or bank numbers to chat output, and chat history exists only in RAM until cleared or closed.

### 4. User-Initiated External Links & Windows OS Features
- **External Links:** Buttons for official IRS pages (`https://www.irs.gov/...`) or Microsoft Store updates (`https://apps.microsoft.com/...`) open in your default browser **only when you explicitly click them** and are governed by the respective website's privacy policy.
- **Optional Windows Voice Typing (`Win + H` in TextoDocx and Local 1040 Guide):** Clicking **Dictate** (in TextoDocx or the microphone button in Local 1040 Guide) invokes the native Windows OS Voice Typing feature (`Win + H`). Personal 1040 itself never transmits audio; if you have enabled Microsoft's "Online speech recognition" in Windows Settings, speech processing is controlled by Windows outside Personal 1040's offline boundary and is governed by Microsoft's Windows privacy settings. Do not dictate SSNs or bank numbers.

### 5. Children's Privacy & Dependents
Personal 1040 is intended for adults preparing U.S. federal tax drafts. Although a taxpayer may enter dependent information (including minor children's names, dates of birth, and SSNs) strictly for local Form 1040 calculation and PDF generation, that data never leaves your computer.

### 6. Your Control, Deletion & Contact
You have 100% control over your local files and may delete individual profiles, delete Vault PDFs, or uninstall and remove `%LOCALAPPDATA%\TaxPrep2026\` (legacy local data folder) at any time.  
Updates to this Privacy Policy are published in the repository and inside the app (**Settings -> Privacy Policy**).  
Support / Privacy Contact: https://github.com/allanbplinux-coder/Personal1040-Privacy/issues

---

## Versión en Español

### 1. Resumen — Arquitectura 100 % Local y Sin Conexión (Offline)
**Personal 1040** es una aplicación de escritorio independiente, 100 % local y sin conexión para la preparación personal de borradores del Formulario Federal 1040 (2026) de EE. UU. (limitada estrictamente a 3 perfiles personales por instalación; sin e-file). **No recopilamos, transmitimos, almacenamos en servidores externos, vendemos ni compartimos datos personales, financieros, fiscales, biométricos ni de telemetría.** La aplicación aplica una política estricta de seguridad (`connect-src 'none'`) y no incluye SDKs de analítica, reportes remotos de fallos ni redes publicitarias.

### 2. Datos Guardados Localmente y Alcance del Cifrado (Cifrado vs. Sin Cifrar)
Toda la información que ingresas o adjuntas permanece exclusivamente en tu computadora Windows dentro de tu carpeta local de usuario (`%LOCALAPPDATA%\TaxPrep2026\` — carpeta técnica local heredada — al instalarse, o `user_data\` en modo desarrollo):
- **Cifrado en Disco (AES-256-GCM + Windows DPAPI):**
  - Perfiles fiscales dentro de `taxprep.db` (nombre técnico heredado de la base de datos: nombres, números de Seguro Social / ITIN, fechas de nacimiento, estado civil, dependientes, ingresos, deducciones, cuentas bancarias y borradores de Notas/TextoDocx por perfil).
  - PDFs fiscales adjuntados y vistas previas del Form 1040 guardadas dentro de la carpeta local `vault\`.
  - La clave maestra local (`master.key.dpapi`) está vinculada a tu cuenta de Windows mediante Windows DPAPI. Al visualizar PDFs de la Bóveda, arrastrar archivos a la Bóveda o generar vistas previas del Form 1040/Exención, los datos se procesan estrictamente en memoria RAM sin escribir archivos temporales sin cifrar en `%TEMP%`.
  - Las credenciales opcionales de bloqueo por usuario/contraseña se almacenan localmente con hash `PBKDF2-HMAC-SHA256` con sal. Al cifrarse localmente con DPAPI sin respaldos remotos, el Desarrollador no puede recuperar contraseñas locales olvidadas ni bases cifradas si formateas Windows o pierdes tu perfil de usuario de Windows.
- **Archivos Exportados por el Usuario SIN Cifrar (Tu Custodia y Responsabilidad):**
  - Personal 1040 **no** exporta respaldos `.zip` sin cifrar de la base de datos.
  - Cuando eliges explícitamente **Guardar Paquete Completo / Exportar PDF** o exportar un archivo `.docx`/`.pdf` de **TextoDocx**, dichos archivos se guardan **sin cifrar** para que puedas imprimirlos, revisarlos con un CPA o conservar copia en tu archivo personal.
  - Debido a que los PDFs del Form 1040 exportados contienen información personal sensible (incluidos SSN y datos bancarios), es tu exclusiva responsabilidad resguardarlos, cifrarlos (por ejemplo, con BitLocker) o eliminarlos de forma segura cuando ya no los necesites.

### 3. Guía Local 1040 Offline (Solo en Memoria RAM)
La Guía Local 1040 integrada opera 100 % sin conexión mediante un motor local determinístico de búsqueda y reglas (`SQLite FTS5` + base de conocimiento fija del IRS 2026), sin acceso a internet ni servidores LLM externos. Nunca muestra ni guarda tu SSN o cuentas bancarias en la conversación, y el historial existe solo en memoria RAM hasta que lo limpias o cierras la app.

### 4. Enlaces Externos Iniciados por el Usuario y Funciones de Windows
- **Enlaces Externos:** Los botones hacia páginas oficiales del IRS (`https://www.irs.gov/...`) o actualizaciones de Microsoft Store (`https://apps.microsoft.com/...`) se abren en tu navegador predeterminado **únicamente cuando haces clic en ellos** y se rigen por las políticas de privacidad de dichos sitios.
- **Dictado por Voz de Windows opcional (`Win + H` en TextoDocx y Guía Local 1040):** El botón **Dictar** (en TextoDocx o el botón de micrófono en la Guía Local 1040) invoca el dictado nativo del sistema operativo Windows (`Win + H`). Personal 1040 nunca transmite audio; si activaste "Reconocimiento de voz en línea" en Configuración de Windows, el procesamiento de voz escapa al control offline de Personal 1040 y se rige por las políticas de privacidad de Windows/Microsoft. Evita dictar SSN o números bancarios.

### 5. Privacidad de Menores y Dependientes
Personal 1040 está diseñada para personas adultas que preparan borradores federales de EE. UU. Aunque el contribuyente puede ingresar datos de dependientes (incluidos menores) únicamente para calcular el Form 1040 local, esos datos nunca salen de tu computadora.

### 6. Control del Usuario, Eliminación y Contacto
Tienes control total sobre tus archivos locales y puedes eliminar perfiles individuales, borrar documentos de la Bóveda o desinstalar y eliminar `%LOCALAPPDATA%\TaxPrep2026\` (carpeta técnica local heredada) en cualquier momento.  
Las actualizaciones de esta Política de Privacidad se publican en el repositorio y dentro de la aplicación (**Ajustes -> Política de Privacidad**).  
Soporte / Contacto de Privacidad: https://github.com/allanbplinux-coder/Personal1040-Privacy/issues
