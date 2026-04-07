# 📝 Todo App

![React](https://img.shields.io/badge/React-18.2.0-blue.svg)
![Vite](https://img.shields.io/badge/Vite-8.0.7-646CFF.svg)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E.svg)
![CSS3](https://img.shields.io/badge/CSS3-1572B6.svg)
![Responsive](https://img.shields.io/badge/Responsive-✓-4CAF50.svg)

Una aplicación de tareas (Todo) moderna y responsiva construida con React y Vite. Incluye modo claro/oscuro, persistencia de datos y una interfaz intuitiva.

## ✨ Características

- ➕ **Agregar tareas** - Crea nuevas tareas fácilmente
- ✅ **Marcar como completadas** - Gestiona el estado de tus tareas
- ✏️ **Editar tareas** - Modifica tareas existentes
- 🗑️ **Eliminar tareas** - Borra tareas que ya no necesitas
- 🔍 **Filtrar tareas** - Ver todas, pendientes o completadas
- 🌙 **Modo oscuro/claro** - Alterna entre temas con un clic
- 💾 **Persistencia automática** - Tus tareas y preferencia de tema se guardan
- 📱 **Diseño responsivo** - Funciona perfecto en móvil y desktop
- ⚡ **Rápido y ligero** - Construido con Vite para máxima performance

## 🚀 Inicio Rápido

### Prerrequisitos

- Node.js (versión 14 o superior)
- npm o yarn

### Instalación

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/todo-app.git
   cd todo-app
   ```

2. **Instala las dependencias:**
   ```bash
   npm install
   ```

3. **Inicia el servidor de desarrollo:**
   ```bash
   npm run dev
   ```

4. **Abre tu navegador:**
   Ve a [http://localhost:5173](http://localhost:5173)

## 🛠️ Scripts Disponibles

- `npm run dev` - Inicia el servidor de desarrollo
- `npm run build` - Construye la aplicación para producción
- `npm run preview` - Vista previa de la build de producción
- `npm run lint` - Ejecuta ESLint para verificar el código

## 🏗️ Tecnologías Utilizadas

- **Frontend Framework:** React 18
- **Build Tool:** Vite
- **Styling:** CSS3 con Custom Properties
- **State Management:** React Hooks (useState, useEffect)
- **Storage:** localStorage API
- **Icons:** Unicode Emojis
- **Linting:** ESLint

## 📁 Estructura del Proyecto

```
todo-app/
├── public/
│   └── vite.svg
├── src/
│   ├── App.jsx          # Componente principal
│   ├── App.css          # Estilos principales
│   ├── main.jsx         # Punto de entrada
│   └── assets/
│       └── react.svg
├── .github/
│   └── copilot-instructions.md
├── index.html
├── package.json
├── vite.config.js
├── eslint.config.js
└── README.md
```

## 🎨 Características de UI/UX

- **Interfaz limpia y minimalista**
- **Animaciones suaves** en las transiciones
- **Feedback visual** para acciones del usuario
- **Accesibilidad** con navegación por teclado
- **Diseño adaptativo** para todos los tamaños de pantalla

## 🔧 Personalización

### Temas
La aplicación incluye dos temas predefinidos (claro y oscuro) que puedes personalizar modificando las variables CSS en `src/App.css`:

```css
:root {
  --bg-color: #ffffff;
  --text-color: #333333;
  /* ... más variables */
}

[data-theme="dark"] {
  --bg-color: #1a1a1a;
  --text-color: #ffffff;
  /* ... más variables */
}
```

### Funcionalidades
Puedes extender la aplicación agregando nuevas características como:
- Categorías de tareas
- Fechas de vencimiento
- Prioridades
- Notificaciones
- Sincronización con backend

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Para contribuir:

1. Fork el proyecto
2. Crea tu rama de feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

## 🙋‍♂️ Soporte

Si tienes alguna pregunta o encuentras un bug, por favor abre un issue en GitHub.

---

**Desarrollado con ❤️ usando React y Vite**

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
