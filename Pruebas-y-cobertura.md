# Pruebas y cobertura

## Estrategia

- **Unitarias:** prueban reglas de dominio y casos de uso sin base de datos ni red. Los
  AppServices se instancian directamente con repositorios falsos (NSubstitute) y un
  `AbpLazyServiceProvider` mínimo que sólo resuelve las dependencias transversales de ABP
  (usuario actual, generador de Ids, mapper y ejecutor LINQ).
- **Integración:** usan SQLite en memoria, el host de pruebas de ABP y clientes externos
  simulados. No requieren Internet.

## Alcance y exclusiones de la cobertura

La cobertura se mide **sólo** sobre el código propio de reglas y casos de uso de
`SmartPantry.Domain` y `SmartPantry.Application`. El archivo `CodeCoverage.runsettings` de la
raíz incluye esos dos ensamblados y excluye:

- ensamblados de test;
- DTOs y contratos sin lógica;
- migraciones y código generado;
- seeders, arranque, módulos, mapeos y configuración;
- el código de ejemplo `Authors`/`Books` que trae la plantilla de ABP (no implementa reglas
  del sistema).

**Por qué:** la cátedra pide medir las reglas y casos de uso, no el andamiaje del framework ni
los tipos de transporte. Excluir la plantilla evita inflar o ensuciar la métrica con código que
no pertenece a la despensa.

## Cómo reproducirla

```bash
dotnet test test/SmartPantry.Domain.Tests/SmartPantry.Domain.Tests.csproj \
  --settings CodeCoverage.runsettings --collect:"Code Coverage;Format=Cobertura"

dotnet test test/SmartPantry.Application.Tests/SmartPantry.Application.Tests.csproj \
  --settings CodeCoverage.runsettings --collect:"Code Coverage;Format=Cobertura"
```

Cada corrida deja un informe Cobertura en `TestResults/`. Para consolidar sin promediar, se unen
las líneas por archivo y número de línea (así no se duplican las de `Domain`, que aparecen en los
dos informes) y se calcula:

```
100 × líneas cubiertas / líneas válidas
```

## Resultado de referencia

- **897 / 954 líneas = 94,0 %**, por encima del mínimo exigido de 70 %.
- Suite completa: 194 pruebas de backend correctas (Domain 64, Application 60, EF Core 70)
  y 26 pruebas de frontend correctas.

## Decisiones y porqué

- **AppServices como unidades:** permite probar ramas y errores que la integración no siempre
  cubre (producto inexistente, código duplicado, ítem ajeno, faltantes de datos) sin depender de
  la base. La integración con SQLite sigue existiendo para persistencia y recorridos reales.
- **Worker con un alcance falso:** se resuelven los repositorios y la unidad de trabajo desde un
  proveedor de servicios de prueba. Así se verifica la orquestación (selección, una unidad de
  trabajo por ítem, salteo de ítems inexistentes) sin login ni base.
- **Idempotencia:** además de la prueba unitaria de `VencimientoManager`, la integración resuelve
  el `VencimientosWorker` real y lo ejecuta dos veces sobre un ítem próximo a vencer; comprueba que
  queda una sola advertencia, con el mismo Id y la misma fecha de cálculo (RF-15).
- **Acceso anónimo:** el arnés base de ABP usa `AddAlwaysAllowAuthorization` para simplificar las
  pruebas funcionales. Para probar el rechazo real se creó el módulo `AccesoAnonimoTestModule`, que
  restaura las implementaciones de autorización de ABP sobre una base SQLite en memoria, y un
  principal anónimo temporal con `ICurrentPrincipalAccessor.Change`. Así se verifica que despensa,
  notas, preferencias, productos, catálogo externo y perfil responden `AbpAuthorizationException` sin usuario (RF-02/05/06/10/11/14).
- **Autenticación en el AppService:** los casos de uso propios usan la política
  `SmartPantry.UsuarioAutenticado` (`UsuarioAutenticadoRequirement`), que se evalúa en el
  interceptor de ABP. No alcanza con el middleware HTTP: una llamada interna anónima tampoco
  ejecuta la operación. La política se basa en el Id del usuario de ABP, porque el arnés de pruebas
  crea identidades sin esquema de autenticación.
