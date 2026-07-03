# AlgoViz

An interactive web application that transforms complex algorithms into intuitive, step-by-step visual animations. Designed for students, educators, and developers to understand how algorithms work through real-time execution.

![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-38BDF8?logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Live Demo

**Live:** *Add your deployment link here*

---

## Preview

> Add screenshots or a GIF here

---

# Features

- Interactive visualization of popular algorithms
- Step-by-step execution with animation
- Play, Pause, Next Step, Previous Step controls
- Adjustable animation speed
- Color-coded comparisons, swaps, pivots, and sorted elements
- Random array generation
- Detailed algorithm explanation
- Time & Space Complexity for every algorithm
- Fully responsive UI
- Runs completely in the browser (No backend required)

---

# Algorithms Included

## Sorting Algorithms

- Bubble Sort
- Selection Sort
- Insertion Sort
- Merge Sort
- Quick Sort
- Heap Sort

## Searching Algorithms

- Linear Search
- Binary Search

### Planned

- BFS
- DFS
- Dijkstra
- Prim's Algorithm
- Kruskal's Algorithm
- Stack Visualization
- Queue Visualization
- Linked List Operations
- Tree Traversals

---

# Tech Stack

- **Next.js**
- **React**
- **TypeScript**
- **Tailwind CSS**
- **React Context API**

---

# How It Works

Instead of directly sorting an array, every algorithm generates a sequence of snapshots representing each significant operation.

Each snapshot stores:

- Current array state
- Compared indices
- Swapped elements
- Pivot/current element
- Sorted portion

The UI simply renders these snapshots sequentially, allowing users to:

- Play animations
- Pause anytime
- Move forward/backward
- Control animation speed

This approach makes algorithm execution easy to understand and debug.

---

# Learning Features

Each algorithm page includes:

- Interactive visualization
- Step-by-step execution
- Pseudocode
- Algorithm explanation
- Time Complexity
- Space Complexity
- Stability
- In-place information
- Best, Average, and Worst Case analysis

---

# Installation

Clone the repository

```bash
git clone https://github.com/samarthhh-19/AlgoViz.git
```

Move into the project

```bash
cd AlgoViz
```

Install dependencies

```bash
npm install
```

Run the development server

```bash
npm run dev
```

Visit

```
http://localhost:3000
```

---

# Project Structure

```
algorithm-visualizer/
│
├── app/
├── components/
├── context/
├── algorithms/
│   ├── sorting/
│   ├── searching/
│   └── graph/
├── utils/
├── public/
└── styles/
```

---

# Available Scripts

Start development server

```bash
npm run dev
```

Build for production

```bash
npm run build
```

Run production server

```bash
npm run start
```

Run tests

```bash
npm test
```

Watch tests

```bash
npm run test:watch
```

Coverage

```bash
npm run test:coverage
```

---

# Roadmap

- [x] Sorting Visualizer
- [x] Searching Visualizer
- [x] Interactive Controls
- [x] Complexity Information
- [ ] Graph Algorithms
- [ ] Tree Algorithms
- [ ] Dynamic Programming Visualizations
- [ ] Pathfinding Algorithms
- [ ] Data Structure Visualizations
- [ ] Custom Code Execution

---

# Why This Project?

Understanding algorithms from static textbook diagrams can be difficult.

AlgoViz bridges that gap by transforming abstract concepts into interactive animations, allowing users to see every comparison, swap, recursive call, and search operation in real time.

It serves as an educational tool for students preparing for coding interviews, learning data structures and algorithms, or teaching algorithm concepts in classrooms.

---

# Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add feature"
```

4. Push to your branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# License

This project is licensed under the MIT License.

---

## Author

**Samarth Dagar**

If you found this project useful, consider giving it a ⭐ on GitHub.
