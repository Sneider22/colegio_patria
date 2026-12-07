<div align="center">

<img src="https://www.colegiopatria.com/images/logo-colegio-patria-caracas.png" alt="Colegio Patria" width="110" />

# Colegio Patria — Sitio institucional

Sitio web oficial de la U.E. Colegio Patria, institución ítalo-venezolana con más de 60 años de trayectoria en Los Chorros, Caracas. Reúne la oferta académica, la identidad del colegio, el registro de pagos y los canales de atención en un solo lugar.

[![Visitar sitio](https://img.shields.io/badge/Visitar_sitio-colegiopatria.com-0052B4?style=for-the-badge&logo=vercel&logoColor=white)](https://www.colegiopatria.com/)
[![Instagram](https://img.shields.io/badge/Instagram-@sccolegiopatria-0052B4?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/sccolegiopatria/)
[![Facebook](https://img.shields.io/badge/Facebook-Colegio_Patria-0052B4?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/p/SC-Colegio-Patria-100063499273001/)

![React](https://img.shields.io/badge/React_19-0D233A?style=for-the-badge&logo=react&logoColor=61DAFB)
![React Router](https://img.shields.io/badge/React_Router_7-0D233A?style=for-the-badge&logo=reactrouter&logoColor=F44250)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-0D233A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)
![Vite](https://img.shields.io/badge/Vite-0D233A?style=for-the-badge&logo=vite&logoColor=A78BFA)

<br />

<img src="./assets/inicio.png" alt="Página de inicio" width="720" />

</div>

## Acerca del proyecto

El sitio permite a los representantes consultar la información de cada nivel, conocer la historia y los valores de la institución y reportar sus pagos sin acudir a la oficina. Está diseñado primero para el teléfono y se adapta a tableta y escritorio.

Toda la información de los niveles académicos sale de una sola fuente de datos, de modo que actualizar materias, requisitos o listas de útiles no requiere modificar cada página por separado. El sitio no utiliza servidor propio: los pagos se reportan por WhatsApp con un mensaje ya ordenado para la administración.

El código fuente se mantiene en un repositorio privado por tratarse del sitio de una institución.

## Funcionalidades

- Página por nivel académico (Preescolar, Primaria, Bachillerato y Diversificado) con descripción, materias, uniforme, requisitos de inscripción y listas de útiles en PDF.
- Registro de pagos: las cuentas bancarias se copian con un clic y el formulario genera un mensaje para el chat de administración por WhatsApp.
- Sección de identidad inspirada en los aros del escudo, donde cada aro muestra la misión, la visión, los símbolos, la historia o los valores, junto con un portal de himnos con sus letras.
- Portal de atención con mapa, datos de contacto, horario, preguntas frecuentes y un botón de WhatsApp presente en todo el sitio.
- Páginas preparadas para buscadores, con un archivo HTML por ruta y mapa del sitio generados al compilar.

## Capturas

<table>
  <tr>
    <td width="50%"><img src="./assets/academia.png" alt="Detalle del nivel de Primaria" /></td>
    <td width="50%"><img src="./assets/identidad.png" alt="Sección de identidad institucional" /></td>
  </tr>
  <tr>
    <td align="center">Detalle de un nivel académico</td>
    <td align="center">Identidad institucional</td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/pagos.png" alt="Cuentas escolares y registro de pago" /></td>
    <td width="50%"><img src="./assets/contacto.png" alt="Portal de atención con datos de contacto" /></td>
  </tr>
  <tr>
    <td align="center">Cuentas escolares y registro de pago</td>
    <td align="center">Portal de atención</td>
  </tr>
</table>

## Tecnologías

| Tecnología | Uso |
|---|---|
| React 19 | Construcción de la interfaz por componentes |
| React Router 7 | Navegación entre secciones y rutas por nivel académico |
| Tailwind CSS 4 | Estilos y diseño adaptable |
| Vite | Entorno de desarrollo y compilación |

## Estructura del proyecto

```
colegio_patria/
├── public/
│   ├── images/              Fotografías de la vida escolar y logo
│   ├── pdf/                 Planilla de inscripción y listas de útiles
│   └── robots.txt
├── scripts/
│   └── seo-pages.mjs        Genera una página HTML por ruta y el mapa del sitio
├── src/
│   ├── components/
│   │   ├── Navbar.jsx       Barra de navegación
│   │   ├── Hero.jsx         Portada de la página de inicio
│   │   ├── About.jsx        Servicios, niveles y actividades extracurriculares
│   │   ├── AcademicLevelDetail.jsx  Página de cada nivel académico
│   │   ├── Mission.jsx      Identidad institucional con los aros del escudo
│   │   ├── Hymns.jsx        Portal de himnos
│   │   ├── Payments.jsx     Cuentas bancarias y registro de pago
│   │   ├── Contact.jsx      Mapa, contacto y preguntas frecuentes
│   │   ├── WhatsAppFAB.jsx  Botón flotante de WhatsApp
│   │   └── Footer.jsx       Pie de página
│   ├── App.jsx              Rutas y datos de los niveles académicos
│   ├── seoRoutes.js         Título y descripción de cada ruta para buscadores
│   └── main.jsx             Punto de entrada de la aplicación
├── index.html
├── package.json
└── vite.config.js
```

## Autor

Desarrollado por **Sneider Araque**.

[![GitHub](https://img.shields.io/badge/GitHub-Sneider22-0D233A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sneider22)
