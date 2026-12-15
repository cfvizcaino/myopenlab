<div align="center">

# Mi OpenLab

**Portal para publicar, organizar y descubrir proyectos de desarrollo.**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Auth_y_Firestore-DD2C00?logo=firebase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)

<img src="./docs/portada.png" alt="Página de inicio de Mi OpenLab" width="850">

</div>

## Qué se puede hacer

- **Explorar** el catálogo público de proyectos sin iniciar sesión.
- **Gestionar** proyectos propios: crearlos, editarlos y eliminarlos.
- **Interactuar** con otros desarrolladores desde el feed y la página de cada proyecto.
- **Adaptar la interfaz** con modo oscuro, alto contraste, tamaño de letra y atajos de teclado.

## Ejecutar

Necesitas Node.js 20 o superior y un proyecto de [Firebase](https://console.firebase.google.com/) con Authentication (correo y contraseña) y Firestore activos.

```bash
git clone https://github.com/cfvizcaino/myopenlab.git
cd myopenlab
npm ci
cp .env.example .env   # completa los datos de tu proyecto de Firebase
npm run dev
```

La configuración web de Firebase queda visible en el navegador. Protege los datos con reglas de seguridad de Firestore.

## Estructura

```text
src/
├── pages/        # Inicio, catálogo, feed, panel y perfil
├── components/   # Tarjetas, formularios y ventanas
├── context/      # Sesión, tema y accesibilidad
├── hooks/        # Autenticación y atajos de teclado
└── utils/        # Conexión con Firebase
```

## Equipo

Proyecto académico de Cristian Vizcaíno, Zharick Oviedo y Germán Centanaro (2025).
