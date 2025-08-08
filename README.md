# algo-traverse - Pathfinding Algorithm Visualizer

A React-based interactive visualization tool for pathfinding algorithms. This project demonstrates various graph traversal and pathfinding algorithms including BFS, DFS, and Dijkstra's algorithm with an intuitive grid-based interface.

## 🌟 Features

- **Interactive Grid**: Click to create walls, set start and end points
- **Multiple Algorithms**: 
  - Breadth-First Search (BFS)
  - Depth-First Search (DFS) 
  - Dijkstra's Algorithm
- **Real-time Visualization**: Watch algorithms explore the grid step by step
- **Performance Metrics**: See execution time for each algorithm
- **Responsive Design**: Built with Tailwind CSS for modern UI

## 🚀 Quick Start

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/algo-traverse.git
   cd algo-traverse
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` to see the application

## 🛠️ Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint for code quality checks
- `npm run deploy` - Deploy to GitHub Pages

## 🎮 How to Use

1. **Set Start Point**: Click on any cell to set it as the starting point (blue)
2. **Set End Point**: Click on another cell to set it as the destination (red)
3. **Create Walls**: Click and drag to create obstacles (black cells)
4. **Choose Algorithm**: Select from BFS, DFS, or Dijkstra
5. **Visualize**: Watch the algorithm find the path in real-time
6. **Reset**: Clear the grid to try different configurations

## 🏗️ Tech Stack

- **Frontend**: React 19 with TypeScript
- **Build Tool**: Vite for fast development and building
- **Styling**: Tailwind CSS for responsive design
- **Icons**: React Icons library
- **Deployment**: GitHub Pages

## 📁 Project Structure

```
GraphCrawler/
├── public/                 # Static assets
│   ├── favicon.ico.png    # App icon
│   └── assets/            # Public images
├── src/
│   ├── algorithms/        # Pathfinding algorithm implementations
│   │   ├── BFS.ts        # Breadth-First Search
│   │   ├── DFS.ts        # Depth-First Search
│   │   └── Dijkstra.ts   # Dijkstra's Algorithm
│   ├── components/        # React components
│   │   ├── Grid.tsx      # Main grid component
│   │   └── Cell.tsx      # Individual cell component
│   ├── Interfaces/        # TypeScript interfaces
│   │   └── types.ts      # Type definitions
│   ├── utils/            # Utility functions
│   │   └── helper.ts     # Helper functions
│   ├── App.tsx           # Main App component
│   └── main.tsx          # Entry point
├── package.json          # Dependencies and scripts
├── vite.config.ts        # Vite configuration
└── tsconfig.json         # TypeScript configuration
```

## 🔧 Development Setup

### For Production Applications

If you are developing a production application, we recommend updating the ESLint configuration to enable type-aware lint rules:

```js
export default tseslint.config({
  extends: [
    // Remove ...tseslint.configs.recommended and replace with this
    ...tseslint.configs.recommendedTypeChecked,
    // Alternatively, use this for stricter rules
    ...tseslint.configs.strictTypeChecked,
    // Optionally, add this for stylistic rules
    ...tseslint.configs.stylisticTypeChecked,
  ],
  languageOptions: {
    // other options...
    parserOptions: {
      project: ['./tsconfig.node.json', './tsconfig.app.json'],
      tsconfigRootDir: import.meta.dirname,
    },
  },
})
```

### Additional React Linting

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default tseslint.config({
  plugins: {
    // Add the react-x and react-dom plugins
    'react-x': reactX,
    'react-dom': reactDom,
  },
  rules: {
    // other rules...
    // Enable its recommended typescript rules
    ...reactX.configs['recommended-typescript'].rules,
    ...reactDom.configs.recommended.rules,
  },
})
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Built with React and TypeScript for modern web development
- Powered by Vite for lightning-fast builds
- Styled with Tailwind CSS for beautiful UI
- Algorithms implemented for educational and visualization purposes

## 📧 Contact

Project Link: [https://github.com/addii155/GraphCrawler](https://github.com/addii155/GraphCrawler)

Live Demo: [https://addii155.github.io/GraphCrawler](https://addii155.github.io/GraphCrawler)
