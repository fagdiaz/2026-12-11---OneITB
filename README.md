# OneITB

Plataforma web institucional integrada de comunidad académica, seguimiento de cursada, empleabilidad y comunicación en tiempo real, desarrollada en el marco de **Prácticas Profesionalizantes III** de la **Tecnicatura Superior en Análisis de Sistemas** del **Instituto Tecnológico Beltrán (ISFT N.º 197 — Sede Avellaneda)**.

## Módulos principales

- **Comunidad académica:** muro institucional con publicaciones, etiquetas, comentarios, reacciones, sistema de seguidores, buscador global e insignias escalables de participación (`Hierro` a `Diamante`).
- **Seguimiento académico con validación docente:** gestión de carreras, materias, correlatividades, comisiones, recursos por materia y calificaciones con trazabilidad del docente que las valida (con adaptador local de demostración para SIU Guaraní; integración institucional real proyectada como evolución futura).
- **Bolsa laboral y CV A4 exportable:** publicación, edición y cierre de ofertas por empleadores, postulación con captura inmutable del CV compartido, filtros por estado de postulación y exportación a formato A4 imprimible.
- **Mensajería privada en tiempo real:** conversaciones por WebSocket (`graphql-transport-ws`), indicadores de no leídos en barra superior y widget flotante, búsqueda de contactos, adjuntos privados autenticados con soporte HTTP 206 y control independiente de privacidad de perfil y teléfono/WhatsApp.
- **Moderación y administración:** cola de reportes, gestión de usuarios, roles (`Administrador`, `Moderador`, `Profesor`, `Estudiante`, `Egresado`, `Empleador`), carreras y materias con auditoría persistente.

## Documentación y entregables de defensa

| Entregable | Formato | Ubicación |
|---|---|---|
| **Memoria Técnica Oficial** (86 págs.) | PDF | [OneITB23_Memoria_Tecnica_PP3_2026_v3_OFICIAL.pdf](docs/entrega_final/salida/OneITB23_Memoria_Tecnica_PP3_2026_v3_OFICIAL.pdf) |
| **Memoria Técnica Oficial** (editable) | DOCX | [OneITB23_Memoria_Tecnica_PP3_2026_v3_OFICIAL.docx](docs/entrega_final/salida/OneITB23_Memoria_Tecnica_PP3_2026_v3_OFICIAL.docx) |
| **Presentación de Defensa** (18 diapositivas) | PPTX | [OneITB-Defensa.pptx](docs/academic/defense/OneITB-Defensa.pptx) |
| **Presentación de Defensa** (compatibilidad) | PPT | [OneITB-Defensa.ppt](docs/academic/defense/OneITB-Defensa.ppt) |
| **Diapositivas de Defensa** (18 págs.) | PDF | [OneITB-Diapositivas.pdf](docs/academic/defense/OneITB-Diapositivas.pdf) |
| **Paquete Maestro de Defensa** (18 págs.) | PDF | [OneITB-Paquete-maestro.pdf](docs/academic/defense/OneITB-Paquete-maestro.pdf) |
| **Diagramas de Arquitectura y Datos** | SVG / PNG / MMD | [docs/academic/diagrams](docs/academic/diagrams) |

## Stack tecnológico

- **Backend:** .NET 8, ASP.NET Core, Entity Framework Core 8.0.6, HotChocolate GraphQL 14.2.0 (HTTP + WebSocket), SQL Server 2022, BCrypt (work factor 12), JWT Bearer + PKCE para Microsoft Entra ID.
- **Frontend:** React 18, Apollo Client 3.7, Vite 8, Tailwind CSS 4, temas `Clean Tech` (claro) y `Tech Noir` (oscuro) con soporte WCAG AA.
- **Infraestructura local y despliegue:** Docker Compose (`SQL Server 2022`), instalador guiado para Windows (`Online` / `Offline` portable) y pipeline de calidad en GitHub Actions.

## Instalación y puesta en marcha (Windows)

### Opción 1 — Instalador guiado (recomendado)

Hacer doble clic en [scripts/Instalar-OneITB23.cmd](scripts/Instalar-OneITB23.cmd) para verificar requisitos (`.NET 8 SDK`, `Node.js 22 LTS`, `Docker Desktop`, `SQL Server 2022`), aplicar migraciones EF Core, inicializar los datos de demostración y levantar Backend + Frontend automáticamente.

Para generar un paquete portable sin conexión a internet (pendrive), ejecutar [scripts/Preparar-Kit-Offline.cmd](scripts/Preparar-Kit-Offline.cmd).

### Opción 2 — Ejecución manual

1. Copiar `.env.example` a `.env` y completar credenciales locales (nunca versionar `.env`).
2. Iniciar SQL Server 2022 con Docker:
   ```powershell
   docker compose up -d
   ```
3. Aplicar migraciones y ejecutar la API (.NET 8):
   ```powershell
   dotnet ef database update --project "API Graphql/Data/Data.csproj" --startup-project "API Graphql/OneITB/GraphQL.csproj"
   dotnet run --project "API Graphql/OneITB/GraphQL.csproj" --launch-profile OneITB
   ```
4. Instalar dependencias e iniciar el Frontend (React 18 / Vite 8):
   ```powershell
   cd FrontEnd/OneItb-FE
   npm ci
   npm run dev
   ```
5. Abrir `http://localhost:5173` (GraphQL API en `https://localhost:44397/graphql`).

## Cuentas de demostración locales

El seeder idempotente (`EnterpriseDemoSeeder`) inicializa cuentas de ejemplo para todos los roles del sistema (contraseña compartida del entorno demo local: `Test1234!`):

| Rol | Usuario demo |
|---|---|
| Estudiante | `estudiante1.ads@itbeltran.com.ar` |
| Egresado | `egresado1@itbeltran.com.ar` |
| Empleador | `empleador1@itbeltran.com.ar` |
| Profesor | `profesor1.ads@itbeltran.com.ar` |
| Moderador | `moderador1@itbeltran.com.ar` |
| Administrador | `admin1@itbeltran.com.ar` |

## Pruebas automatizadas y verificación

```powershell
# Backend (.NET 8 Release — 427 pruebas xUnit)
dotnet build "API Graphql/OneITB/GraphQL.csproj" -c Release
dotnet test "API Graphql/Tests/Services.Tests/Services.Tests.csproj" -c Release --filter "Category!=GOB12SqlConcurrency&Category!=GOB15BcryptBenchmark&Category!=VendorAdvisoryGHSA"

# Frontend (React 18 / Vitest — 477 pruebas en 80 suites)
cd FrontEnd/OneItb-FE
npm test -- --run
npm run build
```

Scripts operativos adicionales en `scripts/`:
- `scripts/Test-DefenseDemoReadiness.ps1` — comprobación estática de prerrequisitos, pilares técnicos y hashes SHA-256 de entregables.
- `scripts/reset-demo-database.ps1 -ConfirmDatabaseReset` — reinicio controlado de la base local con backup previo verificado y doble seed idempotente.
- `scripts/validate-demo-database.ps1` — validación integral de los 6 roles y flujos sobre la base local.

## Alcance de entorno productivo externo

El repositorio corresponde al entregable académico completo y verificado en entorno controlado. El paso a producción pública requiere completar integraciones externas con credenciales del entorno destino (SMTP institucional, Redis administrado, almacenamiento de archivos/CDN con autorización por objeto, cierre de tenant Microsoft Entra ID, observabilidad centralizada y escaneo antimalware).
