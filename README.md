# Treemap Visualizer for CS Education Papers

This project implements an interactive **treemap visualization** of computer science education research papers. It combines **recursive tree data structures**, **data modeling**, and **graphical rendering** with Pygame to transform raw CSV metadata into a dynamic, explorable visualization.

---

## 📌 Features
- **Recursive Tree Structures**: Implemented `Tree`, `FileSystemTree`, and `CategoryTree` classes for modeling nested data.
- **Data Modeling**: Parsed and categorized research papers from `cs1_papers.csv` into hierarchical trees.
- **Debugging Tools**: Console-based tree traversal (`print_dirs.py`) to verify recursive logic.
- **Interactive GUI**: Pygame-based treemap where rectangles encode size and metadata visually.
- **Testing**: Unit tests (`a2_sample_test.py`) ensure correctness of recursive logic and proportional partitioning.

---

## 📂 Project Structure
- `tm_trees.py` – Core tree data structure and treemap partitioning logic  
- `papers.py` – CSV ingestion and category tree generation  
- `print_dirs.py` – Debugging utility for text-based tree inspection  
- `treemap_visualiser.py` – Pygame-based interactive treemap visualization  
- `a2_sample_test.py` – Basic tests for tree behavior and correctness  
- `cs1_papers.csv` – Dataset of CS education research papers  

---

## 🚀 Learning Outcomes
- Designed and manipulated recursive tree structures  
- Applied OOP principles: polymorphism, inheritance, encapsulation  
- Modeled real-world hierarchical data from CSV input  
- Created an interactive visualization using **Pygame**  
- Practiced debugging and testing strategies for recursive systems  

---

## ▶️ How to Run
1. Clone this repository:  
   ```bash
   git clone https://github.com/<your-username>/treemap-visualizer-cs-papers.git
   cd treemap-visualizer-cs-papers
