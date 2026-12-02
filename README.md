# Pre-entrega 4 | AI Automation Avanzado

**Proyecto de automatización de procesos con n8n**

**Autora:** Gabriela Rendón Basabe  
**Workflow:** `checkpoint4\_gabriela\_rendon.json`  
**Plataforma:** n8n

## Descripción

Workflow desarrollado como parte de la Pre-entrega 4 de Integraciones Avanzadas e Interconexión de Sistemas.

El proyecto conecta un sistema multiagente con Gmail, HubSpot CRM y Slack mediante OAuth2. Procesa correos entrantes, aplica controles de seguridad, conserva memoria conversacional, clasifica solicitudes con IA y genera respuestas para revisión humana antes de notificar al equipo.

La solución evita cuatro riesgos principales: bucles de respuestas automáticas, contactos duplicados en el CRM, envío de correos sin aprobación humana y publicación de payloads innecesariamente pesados en el canal del equipo.

## Tecnologías utilizadas

|Tecnología|Uso en el proyecto|
|-|-|
|**n8n**|Orquestación del workflow, controles IF/Switch, nodos Set, manejo de errores y ejecución de subworkflows.|
|**Gmail OAuth2 API**|Recepción de correos mediante trigger y creación de respuestas como borradores.|
|**HubSpot OAuth2 API**|Búsqueda de contactos por email y creación o actualización cuando no existe un registro previo.|
|**Slack OAuth2 API**|Envío de una notificación al canal del equipo después de limpiar el payload.|
|**Google Sheets OAuth2 API**|Persistencia de memoria conversacional, estado y trazabilidad.|
|**Groq**|Detección de spam, consolidación de memoria, resumen y enrutamiento de solicitudes.|
|**JavaScript en nodos Code**|Normalización de datos, preparación de contexto, control de mensajes y registro de ejecución.|

## Funcionalidades

* Recepción de correos con `Gmail Trigger`.
* Filtro inmediato de mensajes automáticos mediante `If no-reply?`.
* Detección de spam asistida por IA.
* Memoria conversacional temporal y persistente en Google Sheets.
* Consolidación periódica de memoria al alcanzar cinco o más mensajes.
* Clasificación de solicitudes y derivación a subworkflows de Billing, Tech Support y Sales.
* Escalamiento Human-in-the-loop para casos que requieren intervención humana.
* Búsqueda previa de contactos en HubSpot para evitar duplicados.
* Creación de respuestas en Gmail como borradores, sin envío automático.
* Limpieza del payload antes de enviar una notificación a Slack.
* Registro de ejecución, trazabilidad y rama de error.

## Arquitectura del workflow

```mermaid
flowchart TD
    A\\\\\\\["Gmail Trigger"] --> B{"IF - ¿es auto-reply?"}
    B -- "Sí" --> C\\\\\\\["Descartar correo"]
    B -- "No" --> D\\\\\\\["Normalizar entrada"]
    D --> E\\\\\\\["Detectar spam con IA"]
    E --> F{"¿Es spam?"}
    F -- "Sí" --> C
    F -- "No" --> G\\\\\\\["Memoria y contexto en Google Sheets"]
    G --> H\\\\\\\["Resumen y datos clave con IA"]
    H --> I\\\\\\\["Actualizar memoria"]
    I --> J\\\\\\\["Router IA"]
    J --> K{"¿Requiere HITL?"}
    K -- "Sí" --> L\\\\\\\["Preparar HITL / Unknown"]
    K -- "No" --> M{"Switch por intención"}
    M --> N\\\\\\\["Worker Billing"]
    M --> O\\\\\\\["Worker Tech"]
    M --> P\\\\\\\["Worker Sales"]
    M --> L
    N --> Q\\\\\\\["Preparar respuesta final"]
    O --> Q
    P --> Q
    L --> Q
    Q --> R\\\\\\\["Consolidar memoria y guardar trazabilidad"]
    R --> S\\\\\\\["Buscar contacto en HubSpot"]
    S --> T{"¿Existe el contacto?"}
    T -- "Sí" --> V\\\\\\\["Crear borrador en Gmail"]
    T -- "No" --> U\\\\\\\["Crear o actualizar contacto"]
    U --> V
    V --> W\\\\\\\["Set - limpiar payload Slack"]
    W --> X\\\\\\\["Enviar notificación Slack"]
```

## Controles evaluados por la consigna

|Control|Implementación|Estado|
|-|-|-|
|IF anti auto-reply inmediatamente después del trigger|`Gmail Trigger` conecta directamente con `If no-reply?`. Las condiciones se combinan con OR, no distinguen mayúsculas y minúsculas y detectan `Auto-reply`, `Out of office`, `Undeliverable`, `no-reply` y `no-reply@`. La rama TRUE termina en `Descartamos email`; la rama FALSE continúa a `Input`.|Cumple|
|Look up antes de Create en el CRM|`Buscar contacto Hubspot` consulta por email con límite de un resultado. `¿Existe usuario?` verifica si se devolvió un `id`; solo la rama FALSE ejecuta `Crear/Actualizar contacto Hubspot`.|Cumple|
|Create Draft con revisión humana|`Crear correo borrador` utiliza el recurso `Draft` y la operación `Create`. El workflow crea el mensaje en borradores y no ejecuta una operación de envío automático.|Cumple|
|Limpieza del payload antes del canal|`Set - Limpiar payload Slack.` conserva únicamente `user\\\\\\\_email`, `subject`, `consulta\\\\\\\_usuario`, `respuesta`, `worker` y `status` antes de `Enviar notificación Slack`.|Cumple|

## Integraciones

|Rol|Herramienta|Operación principal|Autenticación|
|-|-|-|-|
|Casilla de correo|Gmail|Trigger de entrada y creación de borrador|OAuth2|
|CRM|HubSpot|Búsqueda por email y creación o actualización de contacto|OAuth2|
|Canal del equipo|Slack|Publicación de una notificación en el canal seleccionado|OAuth2|

Las credenciales no se incluyen en el archivo exportado. Cada persona que importe el workflow debe crear o seleccionar sus propias credenciales en n8n.

## Permisos mínimos requeridos

El proyecto adopta el principio de menor privilegio: cada conexión debe autorizar únicamente las capacidades necesarias para las operaciones definidas en el workflow.

|Conector|Permisos mínimos requeridos por la consigna|Permisos no necesarios para este flujo|
|-|-|-|
|Gmail|Leer mensajes entrantes y crear o administrar borradores. Con scopes granulares: `gmail.readonly` y `gmail.compose`.|Envío automático (`gmail.send`) y administración de la cuenta.|
|HubSpot|Leer y escribir contactos: `crm.objects.contacts.read` y `crm.objects.contacts.write`.|Negocios, tickets, empresas, marketing y otros objetos no utilizados.|
|Slack|Publicar mensajes (`chat:write`) y leer la lista del canal seleccionado (`channels:read`). Para un canal privado, `groups:read` solo cuando sea indispensable.|Historial de mensajes, archivos, usuarios y administración del workspace.|

Si se modifica un permiso, se debe reconectar la credencial y repetir las pruebas de regresión. Nunca deben publicarse client secrets, access tokens, refresh tokens ni API keys.

## Estructura del repositorio

```text
.
├── README.md
├── `checkpoint4\_gabriela\_rendon.json`
└── docs/
    ├── credentials-oauth2.png
    └── credentials-oauth2.docx
```

* `checkpoint4\\\_gabriela\\\_rendon.json`: exportación del workflow desde n8n.
* `README.md`: documentación técnica y funcional del proyecto.
* `docs/credentials-oauth2.png`: captura de la sección **Credentials** de n8n.
* `docs/credentials-oauth2.docx`: capturas de configuración y ejecución de Gmail, HubSpot y Slack.

## 

## Evidencia de funcionamiento

Se realizaron pruebas funcionales de los controles e integraciones principales:

|Prueba|Resultado esperado|Evidencia observada|
|-|-|-|
|Correo normal|Rama FALSE del IF anti auto-reply y continuación del flujo|Correcto|
|Remitente o asunto automático|Rama TRUE y finalización en `Descartamos email`|Correcto|
|Contacto inexistente en HubSpot|Búsqueda vacía, rama FALSE y creación del contacto|Correcto|
|Contacto existente en HubSpot|Rama TRUE y omisión de la creación duplicada|Correcto|
|Creación del correo|Borrador guardado, sin envío automático|Etiqueta `DRAFT`|
|Limpieza del payload|Solo seis campos llegan a Slack|Correcto|
|Notificación al canal|Mensaje publicado correctamente|Respuesta `ok: true`|
|Ejecución integral|Recorrido completo sin errores|`Succeeded`|

## Evidencia de integraciones

Las evidencias se conservan en dos archivos complementarios:

|Archivo|Evidencia incluida|
|-|-|
|[`docs/credentials-oauth2.png`](docs/credentials-oauth2.png)|Captura de la sección **Credentials** de n8n, con las credenciales configuradas para Gmail, HubSpot y Slack.|
|[`docs/credentials-oauth2.docx`](docs/credentials-oauth2.docx)|Capturas de los nodos y sus ejecuciones: Gmail crea un borrador con la etiqueta `DRAFT`, HubSpot devuelve o crea el registro del contacto y Slack confirma la publicación con `ok: true`.|

!\[Credenciales OAuth2 configuradas en n8n: Gmail, HubSpot y Slack](docs/credentials-oauth2.png)

## Instrucciones de importación

1. Descargar o clonar este repositorio.
2. En n8n, seleccionar **Import from File**.
3. Importar `checkpoint4\_gabriela\_rendon.json`.
4. Crear o seleccionar las credenciales correspondientes para:

   * Gmail OAuth2.
   * HubSpot OAuth2.
   * Slack OAuth2.
   * Google Sheets OAuth2.
   * Groq API.
5. Revisar y volver a seleccionar los recursos que dependen de la instancia:

   * Documento y hojas de Google Sheets.
   * Canal de Slack.
   * Workflows secundarios de Billing, Tech Support y Sales.
6. Mantener el workflow inactivo durante la configuración.
7. Probar cada nodo con **Test step** y luego realizar una ejecución integral.
8. Activar el workflow únicamente después de revisar las ramas de control, las credenciales y los recursos vinculados.

## Seguridad

* El correo se crea como borrador para mantener aprobación humana antes del envío.
* El filtro inicial corta posibles bucles de respuestas automáticas.
* La búsqueda previa en HubSpot reduce el riesgo de contactos duplicados y errores 409.
* El nodo Set evita enviar objetos completos o binarios a Slack y reduce el riesgo de errores 400 por payload mal formado.
* La versión pública del workflow no debe contener tokens, contraseñas, secretos ni datos reales de clientes.
* Antes de publicar las evidencias, se deben anonimizar direcciones de correo, identificadores de canales, mensajes y cualquier contenido operativo sensible.
* Los recursos externos y las credenciales deben configurarse de forma independiente después de importar el workflow.
* Se debe comprobar que los Google Sheets vinculados no tengan acceso público accidental.

## Autora

**Gabriela Rendón Basabe**

## Referencias técnicas

* [Credenciales de Google en n8n](https://docs.n8n.io/integrations/builtin/credentials/google/)
* [Operaciones de borrador de Gmail en n8n](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.gmail/draft-operations/)
* [Credenciales de HubSpot en n8n](https://docs.n8n.io/integrations/builtin/credentials/hubspot/)
* [Credenciales de Slack en n8n](https://docs.n8n.io/integrations/builtin/credentials/slack/)

