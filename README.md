<div align="center">

# 🔍 Sorting Visualizer — Algorithm Comparison & Analysis Tool

**See sorting and searching algorithms race in real time — right in your browser.**

Built with vanilla JavaScript, HTML & CSS. No frameworks, no dependencies, just open and go.

[**🚀 Live Demo**](https://abhinavsai20082004-del.github.io/sorting-visualizer/) · [Report a Bug](https://github.com/abhinavsai20082004-del/sorting-visualizer/issues) · [Request a Feature](https://github.com/abhinavsai20082004-del/sorting-visualizer/issues)

</div>

---

## 💡 What Is This?

Ever wondered *why* your professor keeps saying "Quick Sort is fast, but Merge Sort is safe"? This tool lets you **prove it yourself**. Type in a list of numbers, pick an algorithm, and instantly see:

- The sorted/searched result
- How long it actually took (in milliseconds)
- Its Big-O time & space complexity
- A plain-English note on when to use it

No setup. No installs. Just open `index.html` and start experimenting — or try it live above.

---

## ✨ Highlights

| | |
|---|---|
| ⏱️ **Live Timing** | Every run reports real execution time |
| 📊 **Big-O at a Glance** | Time & space complexity shown for every algorithm |
| 🔀 **4 Sorting Algorithms** | Merge, Quick, Bubble, Heap |
| 🔎 **2 Search Algorithms** | Linear & Binary Search |
| 📈 **Dataset Insights** | Instant min/max and full statistics |
| 🛡️ **Input Validation** | Friendly error messages, no silent failures |
| 🎨 **Polished UI** | Gradient theme, smooth animations |
| 📱 **Fully Responsive** | Looks great on desktop, tablet, and phone |

---

## 🧠 Algorithm Cheat Sheet

### Sorting

| Algorithm | Avg Time | Worst Time | Space | Stable? | Best For |
|---|:---:|:---:|:---:|:---:|---|
| 🏅 **Merge Sort** | O(n log n) | O(n log n) | O(n) | ✅ | Guaranteed performance, linked lists |
| ⚡ **Quick Sort** | O(n log n) | O(n²) | O(log n) | ❌ | Fast in-place sorting |
| 🎓 **Bubble Sort** | O(n²) | O(n²) | O(1) | ✅ | Learning, nearly-sorted data |
| 💎 **Heap Sort** | O(n log n) | O(n log n) | O(1) | ❌ | Guaranteed speed, tight memory |

### Searching

| Algorithm | Time | Space | Requires Sorted Data? | Best For |
|---|:---:|:---:|:---:|---|
| 📍 **Linear Search** | O(n) | O(1) | No | Small or unsorted datasets |
| 🎯 **Binary Search** | O(log n) | O(1) | Yes | Large sorted datasets |

### Analysis

| Operation | Time | Space |
|---|:---:|:---:|
| **Min / Max Finder** | O(n) | O(1) |
| **Full Dataset Analysis** | O(n) | O(1) |

---

## 🚀 Quick Start

**No dependencies required — just a modern browser.**

```bash
# 1. Clone it
git clone https://github.com/abhinavsai20082004-del/sorting-visualizer.git
cd sorting-visualizer

# 2. Open it
open index.html

# — or serve it locally —
python -m http.server 8000
# then visit http://localhost:8000
```

Or skip all of that and just try the **[live demo](https://abhinavsai20082004-del.github.io/sorting-visualizer/)**.

---

## 📖 How to Use It

1. **Enter your data** — comma-separated numbers, e.g. `64, 34, 25, 12, 22`
2. **Pick an algorithm** — click any button (sort, search, or analyze)
3. **Read the results** — output, timing, and complexity appear instantly

<details>
<summary><b>📌 Example: running Merge Sort on <code>5, 2, 8, 1, 9</code></b></summary>

```
Result: [1, 2, 5, 8, 9]
Execution Time: 0.1234 ms
Time Complexity: O(n log n)
Space Complexity: O(n)
Note: Divide & Conquer approach. Excellent for linked lists and external sorting.
```

</details>

---

## 🗺️ Which Algorithm Should I Use?

<table>
<tr><td valign="top">

**Merge Sort** 🏅
Guaranteed O(n log n), stable, great for linked lists and huge external datasets.

**Quick Sort** ⚡
Fast in-place general-purpose sort — just watch out for poor pivots on sorted input.

</td><td valign="top">

**Bubble Sort** 🎓
Best for teaching, tiny lists (<20 items), or data that's already nearly sorted.

**Heap Sort** 💎
Guaranteed speed with constant memory — ideal for memory-constrained systems.

</td></tr>
<tr><td valign="top">

**Linear Search** 📍
Simple and works on any data — best for small or unsorted arrays.

</td><td valign="top">

**Binary Search** 🎯
Blazing fast on sorted data, especially when you'll search the same set repeatedly.

</td></tr>
</table>

---

## 📊 Benchmark Guide

*(Actual times vary by browser, device, and data distribution)*

| Array Size | Bubble Sort | Quick Sort | Merge Sort | Binary Search |
|:---:|:---:|:---:|:---:|:---:|
| 10 | < 0.1ms | < 0.1ms | < 0.1ms | < 0.1ms |
| 100 | ~0.5ms | ~0.2ms | ~0.3ms | < 0.1ms |
| 1,000 | ~5ms | ~1ms | ~2ms | < 0.1ms |
| 10,000 | ~50ms | ~10ms | ~15ms | < 0.1ms |

---

## 🗂️ Project Structure

```
sorting-visualizer/
├── index.html   # Page structure & UI layout
├── code.js      # Algorithm implementations & logic
├── style.css    # Gradient theme & responsive design
├── img.png      # Visualization graphic
└── README.md    # You are here 👋
```

<details>
<summary><b>🔍 What's inside <code>code.js</code>?</b></summary>

**Sorting** — `mergeSortt()`, `quickSortt()`, `bubbleSortt()`, `heapSortt()` (+ helpers `merge()`, `partition()`, `swap()`, `heapify()`)

**Searching** — `linearSearch()`, `binarySearch()`

**Analysis** — `findMin()`, `findMax()`, `findMinMax()`, `analyze()`

**Utilities** — `collectdata()`, `displayResult()`, `showError()`, `copyArray()`

</details>

---

## 📱 Responsive by Design

| Device | Breakpoint | Experience |
|---|:---:|---|
| 🖥️ Desktop | 1024px+ | Full layout, all features visible |
| 📱 Tablet | 768–1023px | Stacked buttons, optimized spacing |
| 📲 Mobile | < 768px | Single column, large tap targets |

---

## 🐛 Known Limitations

- Execution times are approximate and browser-dependent
- Binary Search requires the array to be sorted manually first
- Arrays larger than ~100,000 elements may slow the UI
- Linear Search currently targets a hardcoded value (`5`) — custom input coming soon

## 🚀 On the Roadmap

- [ ] Real-time animated visualization
- [ ] Custom search values for every algorithm
- [ ] Side-by-side comparison mode
- [ ] More algorithms: Insertion, Selection, Shell Sort
- [ ] Multi-run average-case benchmarking
- [ ] Choose data distribution: random / sorted / reverse
- [ ] One-click copy results
- [ ] Dark mode 🌙
- [ ] Export results as CSV

---

## 🤝 Contributing

Contributions are always welcome!

1. Fork the repo
2. Create a branch — `git checkout -b feature/amazing-feature`
3. Commit your changes — `git commit -m 'Add amazing feature'`
4. Push — `git push origin feature/amazing-feature`
5. Open a Pull Request 🎉

---

## 📝 License

Open source under the **MIT License**.

## 👨‍💻 Author

**abhinavsai20082004-del**
[@abhinavsai20082004-del](https://github.com/abhinavsai20082004-del) · [sorting-visualizer on GitHub](https://github.com/abhinavsai20082004-del/sorting-visualizer)

## 📚 Further Reading

- [Big O Notation Guide](https://en.wikipedia.org/wiki/Big_O_notation)
- [Sorting Algorithms Overview](https://en.wikipedia.org/wiki/Sorting_algorithm)
- [Search Algorithms Overview](https://en.wikipedia.org/wiki/Search_algorithm)
- [VisuAlgo — Algorithm Visualizations](https://visualgo.net/)

---

<div align="center">

### ⭐ If this helped you understand algorithms better, consider starring the repo!

**Last Updated:** August 20, 2026 · **Version:** 2.0.0 · **Status:** ✅ Active & Maintained

</div>
