# Identidad, perfil y administración

Cómo resuelve SmartPantry el perfil del usuario (RF-02) y la administración de usuarios (RF-04),
y evidencia de la matriz de acceso ejecutada en entorno local.

## Decisión

Se usan los módulos **Account** e **Identity** de ABP en lugar de código propio:

| RF | Funcionalidad | Cómo se resuelve |
| --- | --- | --- |
| RF-02 | Nombre visible y correo | Módulo Account de ABP, pantalla `/account/manage`. |
| RF-02 | Foto de perfil opcional | Pantalla propia **Mi perfil** (`/profile`) + `PerfilAppService`. |
| RF-04 | Listar usuarios, cambiar rol, deshabilitar cuentas | Módulo Identity de ABP, pantalla `/identity`. |

**Por qué:** ABP ya trae alta, edición, roles, bloqueo y permisos probados y localizados. Reescribirlos
no agrega valor al dominio de la despensa y sumaría riesgo de seguridad. El código propio se limita
a lo que ABP no trae: la foto de perfil.

### Foto de perfil (RF-02)

- Se guarda como data URL en las `ExtraProperties` del `IdentityUser` (columna existente de
  `AbpUsers`), clave `SmartPantry.FotoPerfil`. **No requiere migración ni tabla nueva.**
- `PerfilAppService` (`GET`, `PUT` y `DELETE` sobre `/api/app/perfil/foto`) exige la política
  `UsuarioAutenticado` y opera siempre sobre `CurrentUser`: el cliente nunca envía un Id de usuario,
  así que nadie puede leer ni modificar la foto de otro.
- Validación en el servidor: sólo PNG, JPEG o WEBP en base64, máximo 256 KB decodificados, y los
  primeros bytes deben coincidir con el tipo declarado. La pantalla repite la validación de tipo y
  tamaño antes de enviar.
- Pruebas: `FotoPerfilValidador_Tests`, `PerfilAppServiceTests` (unitarias),
  `PerfilAppService_Tests` (persistencia y aislamiento entre usuarios), `AccesoAnonimo_Tests` y
  `Autorizacion_Tests`.

### Administración de usuarios (RF-04)

- El acceso a `/api/identity/*` lo controlan los permisos `AbpIdentity.*` de ABP. El rol `admin`
  los tiene; un usuario sin rol no.
- En Angular, el menú y la ruta `/identity` usan esos mismos permisos: un usuario común no ve la
  entrada de menú y no puede abrir la ruta.
- Una cuenta con `isActive = false` no puede iniciar sesión.

## Matriz de acceso

**Entorno:** backend `SmartPantry.HttpApi.Host` (Development) + SQL Server 2022 local, base creada
con `SmartPantry.DbMigrator` según el README. Llamadas directas a la API con tokens obtenidos en
`/connect/token` (cliente `SmartPantry_App`).

**Usuarios usados:**

- `admin`: administrador que crea la plantilla de ABP.
- `usuario.comun`: usuario sin roles, creado por el administrador para la prueba.
- `usuario.prueba`: usuario sin roles al que el administrador le cambia el rol y deshabilita.

| Fecha | Caso | Usuario | Esperado | Obtenido | Resultado | Detalle |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-11 12:29 UTC | GET /api/identity/users sin token (petición AJAX, como Angular) | anónimo | 401 | 401 | OK |  |
| 2026-12-11 12:29 UTC | GET /api/identity/users sin token (navegador, sin header AJAX) | anónimo | 302 | 302 | OK | redirige a /Account/Login |
| 2026-12-11 12:29 UTC | GET /api/identity/users | usuario.comun (sin rol) | 403 | 403 | OK |  |
| 2026-12-11 12:29 UTC | GET /api/identity/users | admin | 200 | 200 | OK | totalCount=3 |
| 2026-12-11 12:29 UTC | Permiso AbpIdentity.Users en application-configuration | usuario.comun (sin rol) | False | False | OK | menú y ruta /identity ocultos por permiso |
| 2026-12-11 12:29 UTC | Permiso AbpIdentity.Users en application-configuration | admin | True | True | OK |  |
| 2026-12-11 12:29 UTC | POST /api/identity/users (crear usuario) | usuario.comun (sin rol) | 403 | 403 | OK |  |
| 2026-12-11 12:29 UTC | PUT /api/identity/users/{id} asigna rol admin | admin → usuario.prueba | 200 | 200 | OK | roles=admin |
| 2026-12-11 12:29 UTC | GET /api/identity/users tras recibir rol admin | usuario.prueba | 200 | 200 | OK |  |
| 2026-12-11 12:29 UTC | PUT /api/identity/users/{id} quita el rol | admin → usuario.prueba | 200 | 200 | OK | roles=(ninguno) |
| 2026-12-11 12:29 UTC | PUT /api/identity/users/{id} con isActive=false | admin → usuario.prueba | 200 | 200 | OK |  |
| 2026-12-11 12:29 UTC | Login de cuenta deshabilitada (/connect/token) | usuario.prueba | 400 | 400 | OK | You are not allowed to login! Your account is inactive or needs to confirm your email/phone number. |
| 2026-12-11 12:29 UTC | Rehabilitar cuenta y volver a iniciar sesión | admin → usuario.prueba | 200 | 200 | OK |  |

**Nota sobre el 401:** el cliente Angular de ABP envía `X-Requested-With: XMLHttpRequest`, y con
ese header una llamada anónima recibe `401`. Sin ese header (por ejemplo, abriendo la URL en el
navegador) ABP redirige a `/Account/Login` con `302`. En ningún caso devuelve datos.

### Prueba visual en la UI (11/12/2026)

Ejecutada con Playwright (Chromium) contra Angular (`ng serve`, `http://localhost:4200`) y el mismo
backend, iniciando sesión por la pantalla de login de ABP.

| Caso | Usuario | Resultado |
| --- | --- | --- |
| Menú lateral | `usuario.comun` | No aparece **Administración** ni ningún enlace a `/identity`. |
| Abrir `/identity/users` escribiendo la URL | `usuario.comun` | ABP muestra **"[403] Tu no estás autorizado!"**; no se llama a `/api/identity/users`. |
| Menú lateral y `/identity/users` | `admin` | Aparece **Administración → Gestión de identidades → Usuarios** y se listan los 3 usuarios (`GET /api/identity/users` → 200). |

Capturas:

<img width="2560" height="1600" alt="usuario-comun-1-menu" src="https://github.com/user-attachments/assets/edb0dfcb-2bef-48d1-b341-c6b3055658a9" />
menú del usuario común, sin Administración.
<img width="2560" height="1600" alt="usuario-comun-2-identity-users" src="https://github.com/user-attachments/assets/8e431ce0-b525-40d5-8a9d-b0a588428711" /> 
pantalla 403 al intentar abrir `/identity/users`.
<img width="2560" height="1600" alt="admin-2-identity-users" src="https://github.com/user-attachments/assets/de9777d2-21d0-4ae1-870a-7405d085433b" /> 
mantenimiento de usuarios visto por el administrador.

### Pendiente

- **Bloqueo por intentos fallidos (lockout):** no se ejecutó; se verificó la deshabilitación de la
  cuenta (`isActive = false`).
