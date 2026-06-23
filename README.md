# NoteKeeper - Production-Ready Note-Taking Application

A sophisticated, modern note-taking application built with React, TypeScript, and Zustand. NoteKeeper provides a professional-grade solution for creating, organizing, and managing notes with rich-text editing, advanced filtering, and optional cloud synchronization.

## ✨ Features

### Core Features
- **Create, Edit, Delete, Archive Notes** - Full CRUD operations with autosave
- **Rich-Text Editor** - React Quill integration with comprehensive formatting options
- **Folder Organization** - Nested folder structure for hierarchical note organization
- **Tag System** - Flexible tagging for cross-cutting organization
- **Full-Text Search** - Instant filtering with debounced search
- **Pin Favorites** - Quick access to frequently used notes
- **Dark/Light Themes** - Complete theme support with persistent preferences

### Advanced Features
- **Autosave Functionality** - Automatic saving with configurable intervals
- **Keyboard Shortcuts** - Professional keyboard commands for power users
- **Responsive Design** - Optimized for mobile, tablet, and desktop
- **Export/Import** - Multiple format support (PDF, Markdown, TXT, JSON)
- **Local Storage** - IndexedDB-powered persistent storage
- **Cloud Sync Ready** - Optional cloud synchronization support
- **Authentication Ready** - Built-in auth service for user accounts

### User Experience
- **Modern UI** - Clean, professional design with smooth animations
- **Accessibility** - WCAG compliant with proper ARIA labels
- **Performance** - Optimized rendering with Zustand state management
- **Offline Support** - Full functionality without internet connection
- **Real-time Updates** - Instant UI updates for all operations

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd note-app

# Install dependencies
npm install

# Start development server
npm run dev
```

The application will open automatically at `http://localhost:5173`

### Build for Production

```bash
npm run build
npm run preview
```

## 📦 Project Structure

```
src/
├── components/          # React components
│   ├── App.tsx         # Main app component
│   ├── Header.tsx      # Top navigation bar
│   ├── Sidebar.tsx     # Left sidebar
│   ├── Editor.tsx      # Rich text editor
│   ├── NoteList.tsx    # Note list view
│   ├── NoteItem.tsx    # Individual note card
│   ├── FolderList.tsx  # Folder navigation
│   ├── TagList.tsx     # Tag management
│   └── SearchBox.tsx   # Search interface
├── hooks/              # Custom React hooks
│   └── index.ts        # useKeyboardShortcuts, useAutosave, etc.
├── store/              # Zustand state management
│   └── noteStore.ts    # Global app state
├── services/           # API and database services
│   ├── database.ts     # IndexedDB operations
│   ├── cloud-sync.ts   # Cloud synchronization
│   ├── auth.ts         # Authentication
│   └── index.ts        # Service exports
├── types/              # TypeScript type definitions
│   └── index.ts        # App types and interfaces
├── utils/              # Utility functions
│   ├── index.ts        # General utilities
│   ├── keyboard-shortcuts.ts  # Keyboard handling
│   └── export.ts       # Export utilities
├── styles/             # SCSS stylesheets
│   ├── global.scss     # Global styles
│   ├── app.scss        # App layout
│   ├── header.scss     # Header styles
│   ├── sidebar.scss    # Sidebar styles
│   ├── editor.scss     # Editor styles
│   ├── note-list.scss  # Note list styles
│   ├── note-item.scss  # Note item styles
│   └── search-box.scss # Search styles
└── main.tsx            # Application entry point
```

## 🎮 Keyboard Shortcuts

| Action | Mac | Windows/Linux |
|--------|-----|---------------|
| New Note | Cmd+N | Ctrl+N |
| Save Note | Cmd+S | Ctrl+S |
| Delete Note | Cmd+D | Ctrl+D |
| Archive Note | Cmd+Shift+A | Ctrl+Shift+A |
| Pin Note | Cmd+Shift+P | Ctrl+Shift+P |
| Search | Cmd+K | Ctrl+K |
| Toggle Sidebar | Cmd+B | Ctrl+B |
| Toggle Theme | Cmd+Shift+T | Ctrl+Shift+T |
| Bold | Cmd+B | Ctrl+B |
| Italic | Cmd+I | Ctrl+I |
| Underline | Cmd+U | Ctrl+U |

## 🎨 Theme System

NoteKeeper includes a comprehensive theming system with support for light and dark modes. All colors are defined as CSS variables for easy customization:

```scss
:root {
  --color-primary: #3b82f6;
  --color-secondary: #10b981;
  --color-danger: #ef4444;
  --bg-primary: #ffffff;
  --text-primary: #1f2937;
  /* ... more variables */
}
```

## 📊 State Management

The app uses **Zustand** for efficient state management:

```typescript
// Access store
const { notes, createNote, updateNote } = useNoteStore();

// Create a note
await createNote('My Note', folderId);

// Update a note
await updateNote({ ...note, title: 'Updated' });

// Get filtered notes
const filtered = getFilteredNotes();
```

## 💾 Data Persistence

### Local Storage
- User preferences and theme settings
- Sidebar state

### IndexedDB (Dexie)
- All notes and content
- Folder structure
- Tags and metadata
- Full-text searchable

### Cloud Sync (Optional)
- Configurable sync intervals
- Conflict resolution strategies
- Automatic retry queue

## 🔒 Authentication (Optional)

NoteKeeper includes an authentication service ready for integration:

```typescript
import { authService } from '@services/auth';

// Login
await authService.login({ email, password });

// Register
await authService.register({ email, password, name });

// Logout
authService.logout();

// Check auth status
const isAuthenticated = authService.isAuthenticated();
```

## 📤 Export & Import

### Supported Formats
- **PDF** - Professional formatted documents
- **Markdown** - With full formatting preserved
- **Plain Text** - Simple text files
- **JSON** - Complete note metadata

### Export Usage
```typescript
import { exportNote } from '@utils/export';

exportNote(note, 'markdown');
exportNote(note, 'pdf');
exportNote(note, 'json');
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file:

```env
VITE_API_ENDPOINT=http://localhost:3000/api
VITE_CLOUD_SYNC_ENABLED=false
VITE_AUTH_ENABLED=false
```

### Auto-save Settings

```typescript
// In noteStore.ts
const autoSaveDelay = 2000; // 2 seconds
```

## 🎯 Development

### Commands

```bash
# Development server
npm run dev

# Type checking
npm run type-check

# Linting
npm run lint

# Format code
npm run format

# Build
npm run build

# Preview production build
npm run preview
```

### Code Standards

- **TypeScript**: Strict mode enabled for type safety
- **ESLint**: Enforced code quality rules
- **Prettier**: Automated code formatting
- **Accessibility**: WCAG compliance with semantic HTML

## 📝 API Integration

### Cloud Sync Endpoints

```typescript
// Expected API endpoints
POST /api/sync/notes
POST /api/sync/folders
POST /api/sync/tags
GET /api/sync/updates

// Auth endpoints
POST /api/auth/login
POST /api/auth/register
POST /api/auth/verify
POST /api/auth/password-reset-request
POST /api/auth/password-reset
```

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- **React** - UI framework
- **TypeScript** - Type safety
- **Zustand** - State management
- **React Quill** - Rich text editor
- **Dexie** - IndexedDB wrapper
- **Lucide React** - Icon library
- **Vite** - Build tool

## 📞 Support

For issues, questions, or suggestions, please open an issue on the repository.

## 🗺️ Roadmap

- [ ] Real-time collaborative editing
- [ ] AI-powered note suggestions
- [ ] Note templates
- [ ] Custom themes
- [ ] Browser extension
- [ ] Mobile apps
- [ ] Advanced analytics

---

**NoteKeeper** - Building the future of note-taking, one note at a time.
