# Todo Dashboard

A modern, feature-rich todo list application built with vanilla JavaScript and bundled with Webpack. Organize your tasks with projects, priorities, and smart filtering capabilities.

## Link
[ToDo List](https://rumman05.github.io/ToDo-List/)

## ✨ Features

- **Task Management**: Create, edit, and delete todos with ease
- **Project Organization**: Group tasks into custom projects
- **Priority System**: Four-level priority system (High, Medium, Low, Free) with color coding
- **Smart Due Dates**: Visual indicators for overdue and upcoming tasks
- **Filtering**: Filter tasks by project or view all at once
- **Data Persistence**: All data is saved to localStorage automatically
- **Responsive Design**: Works seamlessly on desktop and mobile devices

## 🚀 Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd todo-dashboard
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open your browser and navigate to `http://localhost:8080`

### Building for Production

To create a production build:

```bash
npm run build
```

The built files will be in the `dist` directory.

## 📁 Project Structure

```
src/
├── index.js          # Main application entry point
├── todo.js           # Todo creation factory
├── project.js        # Project management and data persistence
├── displayTodo.js    # Todo card rendering and UI interactions
├── filter.js         # Project-based filtering functionality
├── formRefresh.js    # Form state management utilities
├── styles.css        # Application styling
└── template.html     # HTML template
```

## 🎯 Usage

### Creating Tasks

1. Click **"+ New Todo"** to open the task creation form
2. Fill in the task details:
   - **Task Name** (required)
   - **Description** (optional)
   - **Due Date** (optional)
   - **Priority** (required): High, Medium, Low, or Free
   - **Project** (defaults to General)
3. Click **"Create Todo"** to save

### Managing Projects

1. Click **"+ New Project"** to create a new project
2. Enter a unique project name
3. Use the project filter dropdown to view tasks by project
4. Delete projects using the **"Delete Project"** button (tasks move to General)

### Task Features

- **Priority Colors**: Each task has a colored left border indicating priority
- **Due Date Warnings**: Overdue tasks show in red, tasks due soon in amber
- **Quick Actions**: Change priority or remove tasks directly from the card
- **Project Tags**: Visual indicators showing which project each task belongs to

## 🛠️ Technical Details

### Architecture

The application follows a modular architecture with separation of concerns:

- **Data Layer**: `project.js` handles all data operations and localStorage persistence
- **UI Layer**: `displayTodo.js` manages DOM manipulation and rendering
- **Business Logic**: Individual modules handle specific functionality (filtering, forms, etc.)
- **Entry Point**: `index.js` coordinates initialization and event handling

### Data Storage

- Uses browser's `localStorage` for data persistence
- Automatic saving on all data changes
- Graceful error handling for storage operations
- Data structure: Projects contain arrays of todo objects

### Styling

- Clean, modern design inspired by productivity apps
- Responsive grid layout using CSS Grid
- Semantic color system for priorities and states
- Smooth animations and hover effects
- Mobile-first responsive design

## 🎨 Customization

### Adding New Priority Levels

1. Update the `priorities` array in `displayTodo.js`
2. Add corresponding CSS classes in `styles.css`
3. Update the form options in `template.html`

### Changing Colors

The color palette is defined in CSS custom properties and classes:
- High Priority: `#FFCBE1` (Pink)
- Medium Priority: `#BCD8EC` (Blue)
- Low Priority: `#D6E5BD` (Green)
- Free Priority: `#FFDAB4` (Orange)

### Adding New Features

The modular structure makes it easy to extend:
1. Create new modules in the `src` directory
2. Import and use in `index.js`
3. Add any required HTML elements to `template.html`
4. Style with CSS in `styles.css`

## 🔧 Development

### Code Style

- ES6 modules with import/export syntax
- Functional programming approach where possible
- Clear separation of concerns
- Consistent naming conventions

### Error Handling

- Form validation for required fields
- Duplicate project name prevention
- localStorage error handling
- Graceful degradation for missing data

## 🐛 Troubleshooting

**Data not persisting**: Check if localStorage is enabled in your browser and not in private/incognito mode.

**Layout issues**: Ensure you're using a modern browser that supports CSS Grid and Flexbox.

**Bundle errors**: Run `npm run build` to check for any webpack compilation issues.

