# Latitud Sur

Sitio web responsive de turismo ficticio desarrollado como proyecto formativo de experiencia práctica en CRM con Salesforce.

> [!NOTE]
> Latitud Sur es una agencia ficticia creada con fines educativos y de portfolio. Los paquetes, precios, datos de contacto, testimonios y nombres de los viajeros son contenido demostrativo.

## Vista previa
Además del trabajo sobre CRM, diseñé y desarrollé una **página web** para la agencia, con el fin de complementar la experiencia del usuario y simular un entorno real de negocio.

![Banner de Latitud Sur](imagenes/banner.jpg)

## Sobre el proyecto

Este proyecto fue desarrollado en el marco de una experiencia práctica como becaria en **Salesforce Argentina**. La propuesta consistió en aprender conceptos de CRM trabajando sobre un caso de prueba para una empresa llamada **Latitud Sur**, basada en una agencia de viajes que no contaba con un sitio web.

El resultado combina una landing page de viajes con un formulario conectado a Salesforce mediante Web-to-Lead, permitiendo simular el recorrido desde la exploración de destinos hasta la captura de un posible cliente.

### Objetivos

- Aplicar conceptos básicos de CRM y gestión de leads.
- Diseñar una interfaz accesible y responsive para una agencia turística.
- Presentar servicios y paquetes de viaje de manera clara.
- Capturar consultas mediante un formulario integrado con Salesforce.
- Practicar HTML, CSS y JavaScript sin depender de frameworks.

## Funcionalidades

- Diseño responsive adaptable a escritorio, tablet y dispositivos móviles.
- Navegación fija con enlaces a las secciones principales.
- Banner principal con animación de entrada.
- Catálogo visual de paquetes turísticos.
- Sección de servicios para vuelos, tours, traslados y hoteles.
- Testimonios demostrativos.
- Animaciones al hacer scroll.
- Desplazamiento suave hacia el formulario de contacto.
- Captura de leads mediante Salesforce Web-to-Lead.

## Tecnologías

| Tecnología | Uso |
| --- | --- |
| HTML5 | Estructura semántica del sitio |
| CSS3 | Diseño, paleta visual y responsive layout |
| JavaScript | Interacciones y animaciones |
| Salesforce Web-to-Lead | Recepción de consultas desde el formulario |
| Google Fonts / Poppins | Tipografía |

No utiliza frameworks, gestores de paquetes ni procesos de compilación.

## Estructura del proyecto

```text
latitud-sur/
├── index.html        # Contenido y estructura de la página
├── css/
│   └── style.css     # Variables, componentes y estilos responsive
├── js/
│   └── script.js     # Scroll suave, animaciones y comportamiento del formulario
├── imagenes/         # Banner, tarjetas, logotipo y recursos visuales
└── README.md
```

## Uso local

El sitio puede ejecutarse directamente desde cualquier navegador.

### Opción 1: abrir el archivo

1. Descarga o clona el repositorio.
2. Abre `index.html` desde el navegador.

### Opción 2: servidor local recomendado

Usando Python:

```bash
cd latitud-sur
python -m http.server 5500
```

Luego visita <http://localhost:5500>.

Si utilizas VS Code, también puedes abrir el proyecto con la extensión **Live Server** y ejecutar `Open with Live Server`.

## Integración con Salesforce

El formulario de contacto envía los datos a Salesforce con el método `POST`.

Campos actuales:

| Campo del formulario | Campo de Salesforce |
| --- | --- |
| Nombre | `first_name` |
| Apellido | `last_name` |
| Correo electrónico | `email` |
| Destino de interés | Campo personalizado `00Nak0000225gu5` |
| Mensaje | `description` |

La integración se configura en `index.html`, dentro del elemento `<form id="formContacto">`.

```html
<form
  id="formContacto"
  action="https://webto.salesforce.com/servlet/servlet.WebToLead"
  method="POST"
>
```

Para conectar el formulario con una organización propia:

1. Inicia sesión en Salesforce.
2. Accede a **Salesforce Classic Setup** o **Setup**.
3. Busca **Web-to-Lead**.
4. Crea o selecciona los campos que recibirán los datos.
5. Genera el código HTML.
6. Sustituye `orgId`, `retURL` y los identificadores de campos personalizados.
7. Prueba el envío desde una organización sandbox o de pruebas antes de usar datos reales.

> [!IMPORTANT]
> Los identificadores de una organización Salesforce pertenecen a una configuración específica y no deben utilizarse con datos reales si no están asociados a tu entorno. Para demostrar el proyecto, se recomienda reemplazar la integración por tu propio Web-to-Lead o mostrarla como mock/prototipo.

## Personalización

- Los colores y variables principales se encuentran en `:root` dentro de `css/style.css`.
- Las secciones y el contenido están en `index.html`.
- Las animaciones y el desplazamiento están en `js/script.js`.
- Las imágenes pueden reemplazarse manteniendo las rutas actuales o actualizando las referencias en el HTML y CSS.
- Antes de publicar, reemplaza los datos ficticios del footer, los testimonios y los precios.

## Decisiones de desarrollo

- Se eligió JavaScript vanilla para mantener el proyecto sencillo y facilitar su comprensión.
- Los estilos se centralizan en un único archivo CSS.
- Las imágenes se almacenan localmente para que el sitio pueda visualizarse sin servicios externos adicionales.
- El formulario utiliza Salesforce Web-to-Lead, sin procesar ni almacenar datos en el repositorio.
- La integración fue diseñada como una demostración educativa; no incluye un backend propio ni validaciones comerciales adicionales.

## Estado actual

Funcionalidades implementadas:

- Landing page completa.
- Diseño responsive.
- Navegación y animaciones.
- Visualización de paquetes y servicios.
- Formulario conectado a Salesforce Web-to-Lead.

Pendientes sugeridos para una versión de producción:

- Agregar datos reales y enlaces de reservas.
- Implementar validaciones y estados visibles de envío.
- Añadir política de privacidad y aceptación de términos.
- Configurar metadata SEO y Open Graph.
- Optimizar imágenes y accesibilidad.
- Reemplazar nombres, testimonios y logos ficticios.
- Incorporar pruebas automatizadas.

## Recursos de marca y créditos

Los recursos gráficos utilizados corresponden al diseño del proyecto formativo y deben revisarse antes de reutilizarse públicamente por cuestiones de derechos de uso.

Google Fonts sirve Poppins mediante una conexión externa; sin internet, el navegador utilizará las fuentes fallback disponibles.

## Licencia

Actualmente este repositorio no incluye un archivo de licencia. Antes de reutilizarlo, distribuirlo o publicar una versión derivada comercialmente, conviene definir una licencia y verificar los derechos de las imágenes y nombres utilizados.

## Autora

Proyecto desarrollado por **Molly** como parte de una experiencia formativa en Salesforce.

---

Si utilizas este proyecto como referencia, puedes mantener la estructura y personalizar la identidad visual, los datos de CRM y el contenido del caso de uso.
