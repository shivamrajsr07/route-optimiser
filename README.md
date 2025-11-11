# 🚗 Route Optimizer

An intelligent **AI-powered route optimization system** with interactive visualizations, powered by **Dijkstra’s algorithm**, **WebAssembly**, and real-world geodata for fast, accurate, and educational route planning.

---

## 🌍 Overview

**Route Optimizer** is a next-generation route planning and visualization platform that calculates the most efficient travel path between multiple destinations.

It blends **graph theory**, **AI-driven optimization**, and **real-world map APIs** to build a smart system for logistics, delivery networks, and educational demos of shortest-path algorithms.

This project demonstrates how cutting-edge web technologies and algorithms can turn complex pathfinding into an engaging visual experience.

---

## 💡 Novelty & Innovation

- 🚀 **Hybrid Optimization Core** – Combines **Dijkstra’s Algorithm**, **WebAssembly**, and **OpenRouteService** data for near-native computation speed.  
- 🎯 **Dual-Mode System** – 
  - **Smart Trip Planner** for real-world route optimization.  
  - **Route Designer** for simulating custom networks and weights.  
- 🧠 **Algorithm Visualization** – Real-time step-by-step animation of how Dijkstra’s algorithm explores and discovers optimal routes.  
- ⚙️ **Custom Weighted Graphs** – Users can design their own node networks and modify weights interactively.  
- 🌗 **Adaptive Interface** – Modern UI built with **Tailwind CSS** and **Shadcn/UI**, featuring dark/light themes and accessibility support.  
- 📈 **High Performance with WASM** – Computationally heavy logic runs inside **WebAssembly**, ensuring smooth real-time rendering.  

---

## 🎬 Demo

<div align="center">
  <img src="public/route-optimizer-demo.gif" alt="Route Optimizer Demo" width="800">
</div>

> **Tip:** Replace this GIF with your app recording. It should demonstrate location search, route generation, and Dijkstra’s visualization.

---

## ⚙️ Core Features

### 🧭 Smart Trip Planner
- Search and add **multiple real-world destinations** using OpenStreetMap’s Nominatim API  
- Find the **shortest path** across all destinations using **Dijkstra’s algorithm**  
- Visualize the algorithm’s exploration process step-by-step  
- Auto-zoom map with **numbered location markers**  
- Display **distance, travel mode, and stop order** dynamically  
- Export optimized routes as **JSON** or share them instantly  
- Choose between **driving, walking, or cycling** modes  
- **Dark/Light theme toggle** with smooth transitions  

### 🧩 Route Designer
- Build a **custom graph** with draggable nodes and weighted edges  
- Modify edge weights manually to simulate distances or times  
- View **real-time shortest path results**  
- Visualize how Dijkstra’s algorithm explores the graph  
- High-speed rendering powered by **WebAssembly**

---

## 🧠 Tech Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | React + TypeScript |
| **Maps & Visualization** | Leaflet.js + OpenStreetMap |
| **Routing Engine** | OSRM + Dijkstra’s Algorithm |
| **Performance Layer** | WebAssembly (WASM) |
| **Styling** | Tailwind CSS + Shadcn/UI |
| **Build Tool** | Vite |
| **APIs** | Nominatim API, OpenRouteService |

---

## 🚀 Getting Started

### Prerequisites
- Node.js **v16+**
- npm (or yarn)

### Installation
```bash
git clone https://github.com/<your-username>/route-optimizer.git
cd route-optimizer
npm install
npm run dev
