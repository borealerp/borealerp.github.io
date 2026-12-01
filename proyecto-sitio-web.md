# Proyecto: sitio web de Boreal ERP Solutions

## Resumen

Este proyecto crea la primera presencia digital de **Boreal ERP Solutions**, una
marca independiente especializada en consultoría, implementación y desarrollo
sobre Odoo. El sitio está diseñado para iniciar la actividad comercial con una
infraestructura gratuita, sencilla de mantener y preparada para crecer.

La web se publica mediante GitHub Pages en:

<https://borealerp.github.io>

## Objetivo

Presentar una propuesta profesional y confiable que permita:

- Dar a conocer la marca Boreal ERP Solutions.
- Explicar los servicios ofrecidos de forma clara.
- Atender empresas de Latinoamérica, el Caribe y España.
- Captar consultas mediante correo electrónico.
- Ofrecer colaboración técnica de marca blanca a otras consultoras y agencias.
- Construir una base que posteriormente pueda ampliarse con dominio propio,
  casos de éxito, contenidos y nuevos canales de contacto.

## Posicionamiento

### Marca

**Boreal ERP Solutions**

### Propuesta de valor

Consultoría, desarrollo e implementación de soluciones Odoo claras,
mantenibles y alineadas con la operación de cada organización.

### Público objetivo

El sitio se dirige a dos grupos:

1. Empresas que utilizan Odoo o están evaluando su implementación.
2. Consultoras, agencias tecnológicas y equipos de implementación que necesitan
   capacidad adicional mediante servicios de marca blanca.

### Cobertura

- Latinoamérica.
- Caribe.
- España.
- Atención remota en español.

### Experiencia comunicada

- Más de tres años de experiencia.
- Trabajo con versiones de Odoo desde la 13 hasta la 20.

No se publican proyectos, clientes, testimonios ni cifras de resultados porque
actualmente no existe autorización para mostrar esa información. Esta decisión
evita crear afirmaciones que no puedan verificarse.

## Servicios presentados

### Servicios directos

- Implementación y configuración.
- Análisis funcional.
- Desarrollo de módulos personalizados.
- Migración entre versiones.
- Integraciones con plataformas externas.
- Soporte, mantenimiento y evolución.
- Puesta en marcha y capacitación.

### Servicios de marca blanca

- Refuerzo técnico para consultoras y agencias.
- Adaptación a las herramientas y metodología del contratante.
- Entrega bajo la identidad comercial acordada.
- Colaboración por tareas, bolsas de horas o proyectos definidos.

## Metodología comunicada

La web presenta un proceso de cinco etapas:

1. **Entender:** conocer el proceso, el problema y el resultado esperado.
2. **Delimitar:** definir alcance, prioridades, riesgos y aceptación.
3. **Construir:** configurar o desarrollar mediante entregas verificables.
4. **Validar:** comprobar la solución antes de incorporarla a la operación.
5. **Acompañar:** documentar y apoyar su evolución posterior.

## Identidad visual

Se adoptó una dirección visual corporativa inspirada en la aurora boreal:

- Fondo azul oscuro para transmitir solidez y profundidad técnica.
- Verde menta y azul claro como acentos asociados a claridad y evolución.
- Composición limpia, sin utilizar el logotipo oficial de Odoo.
- Símbolo propio basado en una forma geométrica ascendente.
- Diseño adaptable a computadoras, tabletas y teléfonos.

La identidad original denominada “Boreal Cloud Solutions” se adaptó a la nueva
marca **Boreal ERP Solutions**. La nube original se sustituyó por **Boreal
North**, una evolución del símbolo triangular inicial. Su forma ascendente
evoca norte, aurora, dirección y las capas coordinadas de un sistema ERP, sin
utilizar ni imitar el logotipo oficial de Odoo.

El conjunto se reconstruyó para uso digital:

- Descriptor actualizado a `ERP SOLUTIONS`.
- Fondo transparente.
- Versión horizontal para fondos claros.
- Versión horizontal con contraste para fondos oscuros.
- Isotipo independiente para aplicaciones compactas.
- Favicon derivado del mismo símbolo para conservar reconocimiento visual.
- Proporciones y espaciado tipográfico ajustados para encabezados web.

Los activos se almacenan en `assets/brand/` y el sitio utiliza SVG para evitar
pérdida de calidad en pantallas de alta densidad.

Durante la revisión se redujo el tamaño del encabezado principal para lograr
una presencia más institucional y menos promocional. El título principal tiene
un máximo de `3.7rem` en pantallas amplias y `2.75rem` en móviles.

## Estructura de la página

1. Encabezado y navegación.
2. Presentación principal y propuesta de valor.
3. Datos resumidos de experiencia y cobertura.
4. Servicios profesionales.
5. Referencias técnicas y proyectos propios.
6. Colaboración de marca blanca.
7. Metodología de trabajo.
8. Llamada a contacto.
9. Aviso de independencia respecto a Odoo S.A.

## Referencias técnicas integradas

La portada enlaza cuatro fichas individuales construidas a partir de copias de
portafolio saneadas y documentación verificable:

- Gestión de visitas comerciales en campo sobre Odoo 17.
- Marketplace geolocalizado conectado a Odoo 18.
- Integración asíncrona RIPS entre Odoo 19 y FastAPI.
- Migración asistida de seguridad con objetivo Odoo 20.

Se presentan como proyectos propios, MVP o referencias técnicas según su
estado. No se describen como implementaciones de clientes ni como productos
listos para producción. Cada ficha declara sus limitaciones y utiliza una
llamada a contacto relacionada con el problema abordado.

La suite Dual Currency y el caso de consolidación multicompañía no se incluyen
todavía porque su preparación pública permanece pendiente. La aplicación
Código Vial Android queda fuera de la portada principal para conservar el foco
comercial en Odoo y ERP.

## Arquitectura técnica

El sitio utiliza tecnologías web estándar y no requiere proceso de compilación:

- HTML semántico.
- CSS adaptable con variables y media queries.
- JavaScript mínimo para navegación móvil, encabezado y año del pie de página.
- SVG propio para el icono del sitio.
- GitHub Pages como alojamiento gratuito.

No utiliza frameworks, bases de datos, cookies, analítica ni dependencias de
terceros. Esto reduce el mantenimiento, mejora la velocidad y evita costos de
infraestructura en esta primera etapa.

## Archivos principales

```text
.
├── assets/
│   ├── brand/
│   │   ├── boreal-erp-horizontal.svg
│   │   ├── boreal-erp-horizontal-dark.svg
│   │   └── boreal-mark.svg
│   └── favicon.svg
├── docs/
│   └── proyecto-sitio-web.md
├── proyectos/
│   ├── crm-visitas.html
│   ├── marketplace.html
│   ├── migracion-seguridad.html
│   └── rips-fastapi.html
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Contacto configurado

El canal inicial es:

`borealerpsolutions@gmail.com`

Los botones de contacto abren el cliente de correo del visitante con un asunto
predefinido. No existe aún un formulario ni almacenamiento de datos personales.

## Consideraciones sobre la marca Odoo

El sitio presenta a Boreal ERP Solutions como proveedor independiente. No se
utilizan insignias de partner ni se afirma una asociación oficial con Odoo S.A.
El pie de página incluye el siguiente aviso:

> Boreal ERP Solutions es un proveedor independiente de servicios profesionales
> y no es partner oficial de Odoo S.A. Odoo es una marca registrada de Odoo S.A.

## Publicación

El repositorio de publicación es:

<https://github.com/borealerp/borealerp.github.io>

GitHub Pages debe utilizar:

- Fuente: `Deploy from a branch`.
- Rama: `main`.
- Carpeta: `/(root)`.

Cada cambio confirmado en la rama `main` genera automáticamente una nueva
publicación. GitHub puede tardar algunos minutos en reflejarla.

## Validaciones realizadas

- Comprobación de errores de espacios y formato mediante `git diff --check`.
- Comprobación de sintaxis de JavaScript mediante `node --check`.
- Revisión de enlaces internos y archivos requeridos.
- Inclusión de navegación por teclado y enlace para saltar al contenido.
- Respeto a la preferencia del sistema para reducir animaciones.

La revisión visual final debe repetirse en navegadores y dispositivos reales
después de cada cambio importante.

## Próximos pasos recomendados

1. Revisar la redacción y la escala visual en computadora y teléfono.
2. Añadir un canal profesional de LinkedIn cuando esté disponible.
3. Incorporar WhatsApp empresarial si se decide utilizarlo públicamente.
4. Adquirir un dominio propio cuando exista presupuesto.
5. Configurar correo con dominio propio en una etapa posterior.
6. Añadir casos de éxito únicamente cuando exista autorización del cliente.
7. Crear páginas legales y de privacidad si se incorpora un formulario,
   analítica, cookies o tratamiento adicional de datos.
8. Incorporar versiones en otros idiomas solamente si existe capacidad real de
   atención en ellos.

## Estado del proyecto

La primera versión funcional está construida y publicada. El proyecto se
encuentra en fase de revisión visual y ajuste de contenido.
