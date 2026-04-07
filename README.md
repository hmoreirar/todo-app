# Todo App

![React](https://img.shields.io/badge/React-18.2.0-blue.svg)
![Vite](https://img.shields.io/badge/Vite-8.0.7-646CFF.svg)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E.svg)
![CSS3](https://img.shields.io/badge/CSS3-1572B6.svg)
![Responsive](https://img.shields.io/badge/Responsive-Yes-4CAF50.svg)

Una aplicación de tareas moderna y responsiva construida con React y Vite. Incluye modo claro/oscuro, persistencia de datos y una interfaz intuitiva.

## Características

- Agregar tareas nuevas fácilmente
- Marcar tareas como completadas
- Editar tareas existentes
- Eliminar tareas que ya no necesitas
- Filtrar tareas por estado (Todas, Pendientes, Completadas)
- Alternar entre modo claro y oscuro
- Persistencia automática de tareas y preferencias
- Diseño completamente responsivo para móvil y desktop
- Construido con Vite para máxima velocidad

## Inicio Rápido

### Prerrequisitos

- Node.js (versión 14 o superior)
- npm o yarn

### Instalación

1. Clona el repositorio:
   ```bash
   git clone https://github.com/hmoreirar/todo-app.git
   cd todo-app
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```

4. Abre tu navegador en [http://localhost:5173](http://localhost:5173)

## Scripts Disponibles

- `npm run dev` - Inicia el servidor de desarrollo
- `npm run build` - Construye la aplicación para producción
- `npm run preview` - Vista previa de la build de producción
- `npm run lint` - Ejecuta ESLint para verificar el código

## Tecnologías Utilizadas

- **React 18** - Librería de frontend
- **Vite** - Build tool y dev server
- **CSS3** - Estilos con custom properties
- **React Hooks** - Estado y efectos
- **localStorage** - Persistencia de datos

## Estructura del Proyecto

```
todo-app/
├── public/
│   └── vite.svg
├── src/
│   ├── App.jsx          # Componente principal
│   ├── App.css          # Estilos
│   ├── main.jsx         # Entrada
│   └── assets/
├── .github/
│   └── copilot-instructions.md
├── index.html
├── package.json
├── vite.config.js
├── eslint.config.js
└── README.md
```

## Funcionalidades

### Modo Claro/Oscuro

La aplicación incluye dos temas que se pueden alternar con un botón en la interfaz. Tus preferencias se guardan automáticamente.

```css
:root {
  --bg-color: #ffffff;
  --text-color: #333333;
}

[data-theme="dark"] {
  --bg-color: #1a1a1a;
  --text-color: #ffffff;
}
```

### Persistencia

Todas las tareas y tu preferencia de tema se guardan en localStorage, por lo que tu información persiste incluso después de cerrar el navegador.

## Extensiones Futuras

Puedes extender esta aplicación con:
- Categorías de tareas
- Fechas de vencimiento
- Niveles de prioridad
- Notificaciones
- Sincronización con backend

## Contribuir

Las contribuciones son bienvenidas. Para contribuir:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/NuevaCaracteristica`)
3. Commit tus cambios (`git commit -m 'Agregar nueva característica'`)
4. Push a la rama (`git push origin feature/NuevaCaracteristica`)
5. Abre un Pull Request

## Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

## Soporte

Si encuentras algún problema o tienes preguntas, abre un issue en GitHub.

---

Desarrollado con React y Vite

Preview the production build:
```
npm run preview
```

## Usage

- Enter a new todo in the input field and click "Add" or press Enter.
- Click the checkbox to mark a todo as completed.
- Click "Edit" to modify a todo's text.
- Click "Delete" to remove a todo.
- Use the filter buttons to view all, pending, or completed todos.

All todos are automatically saved to your browser's localStorage and will persist between sessions.

## Technologies Used

- React
- Vite
- CSS3
- localStorage API
