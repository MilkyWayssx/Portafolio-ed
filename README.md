# Portafolio Web · Eduardo Pérez

Portafolio personal desarrollado con **HTML, CSS y JavaScript puro**, inspirado en la estética retro de escritorio / sistema operativo (*Eduardo Pérez OS*) con elementos visuales tipo cielo, ventanas clásicas, barra de tareas inferior y mensajero interactivo.

---

## Características principales

- **Multi-idioma (ES / EN / FR):** Cambio dinámico de todos los textos mediante atributos `data-texto` y diccionario en `js/main.js`, con preferencia guardada en `localStorage` (`lang`).
- **Modo claro y modo oscuro:** Respeta la preferencia del sistema (`prefers-color-scheme: dark`), aplica el tema antes del renderizado inicial para evitar parpadeos y guarda la selección del usuario en `localStorage` (`tema`).
- **Navegación adaptativa:** Menú fijo que cambia de estilo según la sección visible (`cielo` o `papel`), resalta automáticamente la sección activa al hacer scroll e incluye menú hamburguesa accesible (cierre con clic externo o tecla `Escape`).
- **Mini-juego integrado:** Juego *"Atrapa al pez"* dentro de la ventana de perfil, jugable tanto con ratón como con teclado (`Enter` o `Espacio`).
- **Visor de certificaciones en PDF:** Previsualización integrada mediante `<object>` y enlace directo para abrir cada certificado.
- **Contacto tipo mensajero:** Interfaz de chat que prepara un correo (`mailto:`) con el mensaje escrito por el visitante y muestra la hora actual sincronizada con la barra de tareas.
- **Diseño responsivo:** Adaptable a escritorio, tabletas y dispositivos móviles sin dependencias externas de CSS o JS (únicamente Google Fonts para `Playfair Display` y `Lora`).

---

## Secciones del sitio

1. **Inicio (`#inicio`)**: Portada principal con título, cargo e iconos flotantes decorativos.
2. **Sobre mí (`#sobre-mi`)**:
   - Ventana de perfil con presentación académica (UPSIN · Tecnologías de la Información e Innovación Digital), enlaces a GitHub, LinkedIn y correo, descarga de CV (`assets/certificados/cv.pdf`), listado de tecnologías (`HTML`, `CSS`, `Java`, `JavaScript`, `C++`, `Git`), idiomas y mini-juego.
   - Bloque de **Mis servicios** dividido en *Sitios web*, *Interfaces* y *Programación*.
3. **Proyectos (`#proyectos`)**:
   - **Machagos** (`HTML`, `CSS`, `JavaScript`) — Comercio en línea de bebidas con tapioca ([Demo](https://machagos.netlify.app/)).
   - **Fixteca** (`Angular`, `Tailwind CSS`, `JavaScript`, `Node.js`) — Plataforma para conectar usuarios con profesionales de reparaciones domésticas ([Demo](https://fixteca.netlify.app/)).
   - **Salón de Belleza Nicol** (`HTML`, `CSS`) — Sitio web informativo con animaciones ([Demo](https://animated-bienenstitch-b222e8.netlify.app/)).
4. **Certificaciones (`#certificaciones`)**:
   - *C Essentials 1* (Cisco Networking Academy)
   - *CCNA: Introduction to Networks* (Cisco Networking Academy)
   - *CCNA: Switching, Routing and Wireless Essentials* (Cisco Networking Academy)
   - *Excel – Curso Microsoft*
5. **Contacto (`#contacto`)**: Ventana de conversación con área de texto y envío por correo electrónico.



## Autor y contacto

**Eduardo Pérez**
- GitHub: [github.com/2025030454-svg](https://github.com/2025030454-svg)
- LinkedIn: [linkedin.com/in/eduardo-perez-045158449](https://www.linkedin.com/in/eduardo-perez-045158449/)
- Correo: [2025030454@upsin.edu.mx](mailto:2025030454@upsin.edu.mx)
