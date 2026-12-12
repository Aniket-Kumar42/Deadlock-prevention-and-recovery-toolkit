# Deadlock-Prevention-and-Recovery-Toolkit 

This Python program helps in **detecting and preventing deadlocks** in a system using the **Banker's Algorithm** and **Resource Allocation Graphs (RAGs)**. It checks for safe states, detects deadlocks, and visualizes the resource allocation graph.

---

## ** Features**  
**Detects Deadlock** using Resource Allocation Graphs  
**Checks Safe State** with Banker's Algorithm  
**Finds Deadlock Cycles** if present  
**Visualizes Resource Allocation Graph** with NetworkX  
**Handles Edge Cases** like incorrect input sizes  

---

## **🛠 How It Works**  

### **1️⃣ Deadlock Detection**  
- Builds a **Resource Allocation Graph (RAG)**
- Uses **cycle detection** to identify deadlocks

### **2️⃣ Safe State Checking**  
- Uses the **Banker’s Algorithm**  
- Tries to find a **safe sequence** of process execution  
- If a **safe sequence exists**, the system is safe ✅  
- If not, **deadlock exists** ❌  

### **3️⃣ Graph Visualization**  
- Uses **NetworkX & Matplotlib**  
- **Processes → Blue nodes**  
- **Resources → Red nodes**  
- **Edges show dependencies**  

---

## **Code Structure**  

- **`DeadlockToolkit`**: Core class for deadlock detection  
- **`simulate_scenario()`**: Runs the entire deadlock detection process  
- **`is_safe_state()`**: Checks if system is in a safe state  
- **`detect_deadlock()`**: Detects cycles in RAG  
- **`visualize_graph()`**: Displays resource allocation graph  
- **`get_user_input()`**: Handles user input  

---

## **Execution Guide**  
 
### Step 1: Create and activate venv

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### Step 2: Download requirements

```bash
pip install -r requirements.txt
```

### Step 3: Run Deadlock.py

```bash
python Deadlock.py
```

---

### **Input Format**  
1️⃣ **Enter Number of Processes & Resources**  
2️⃣ **Enter Available Resources** (space-separated)  
3️⃣ **Enter Allocation Matrix** (row by row)  
4️⃣ **Enter Max Demand Matrix** (row by row)  

### **Example Input**
```
Enter the number of processes: 3
Enter the number of resources: 2

Enter available resources (space-separated):
1 1

Enter allocation matrix row by row (space-separated values):
Row 1: 0 1
Row 2: 2 0
Row 3: 3 2

Enter max demand matrix row by row (space-separated values):
Row 1: 3 2
Row 2: 2 2
Row 3: 4 3
```

---

## **Example Output**
```
Allocation Matrix:
 [[0 1]
 [2 0]
 [3 2]]
Max Demand Matrix:
 [[3 2]
 [2 2]
 [4 3]]
Available Resources:
 [1 1]

System is in a SAFE STATE.
```
*(A graph visualization of the resource allocation is also displayed.)*