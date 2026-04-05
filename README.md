# PART-3---I-O-API-s-Exception-Handling
# 📂 File Handling & REST API Integration

A Python-based Jupyter Notebook project that covers two core programming concepts — **file handling** and **REST API interaction** — using only built-in Python libraries and the `requests` module.

---

## 📁 Project Structure

```
📦 part3-api-files
 ┗ 📓 part3_api_files.ipynb
```

---

## 📌 Features

### ✅ Task 1 — File Handling

- Creates a local directory (`MyFiles/`) and a text file `python_notes.txt`
- Writes 5 Python topic notes to the file
- Appends 2 additional topics using append mode
- Reads and displays the file content **line by line with line numbers**
- Counts the **total number of lines** in the file
- Accepts a **keyword from user input** and searches for matching lines (case-insensitive)

### ✅ Task 2 — REST API Integration (DummyJSON)

Uses the public API at `https://dummyjson.com/products` to demonstrate real-world HTTP operations:

| Part | Operation | Description |
|------|-----------|-------------|
| A | **GET** | Fetch and display 20 products in a formatted table (ID, Title, Category, Price, Rating) |
| B | **GET by Category** | Fetch all products in the `laptops` category |
| C | **Filter + POST** | Filter products by price range and sort by price; POST a new custom product |
| D | **Interactive Lookup** | Loop-based product lookup by ID (1–100) with full input validation and error handling |

#### 🔒 Error Handling Covered
- `ConnectionError` — no internet
- `Timeout` — slow response
- `ValueError` — invalid input type
- Out-of-range ID validation
- `404` — product not found

---

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook or JupyterLab
- `requests` library

### Installation

```bash
# Install requests if not already installed
pip install requests

# Clone the repository
git clone https://github.com/your-username/part3-api-files.git

# Navigate into the folder
cd part3-api-files

# Launch the notebook
jupyter notebook part3_api_files.ipynb
```

> Run each cell **sequentially from top to bottom** for correct output.  
> An active internet connection is required for Task 2.

---

## 🌐 API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/products?limit=20` | GET | Fetch 20 products |
| `/products/category/laptops` | GET | Fetch all laptops |
| `/products/{id}` | GET | Fetch a product by ID |
| `/products/add` | POST | Add a new product |

**Base URL:** `https://dummyjson.com/products`

---

## 🛠️ Built With

- **Python 3** — Core logic
- **requests** — HTTP API calls
- **pathlib** — File path handling
- **Jupyter Notebook** — Interactive environment

---

## 👩‍💻 Author

**Spoorthi M**  
**Student_id : bitsom_ba_2511762**

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
