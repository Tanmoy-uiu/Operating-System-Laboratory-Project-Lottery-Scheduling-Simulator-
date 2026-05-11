# Lottery Scheduling Simulator 🎟️

A C++ implementation of the **Lottery Scheduling** CPU scheduling algorithm, built as a university assignment project.

---

## 📌 What is Lottery Scheduling?

In Lottery Scheduling, each process is assigned a number of **tickets**. The scheduler holds a lottery every time slice — it picks a random ticket number, and whichever process holds that ticket gets to run for one time slice (quantum).

- A process with **more tickets** has a higher chance of winning.
- A process with **fewer tickets** still has a chance — so **no process starves**.

---

## 📁 Project Structure

```
lottery-scheduling/
│
├── lottery.cpp       # Main source code
└── README.md         # Project documentation
```

---

## ⚙️ How It Works

1. At each time step, collect all **eligible processes** (arrived and not yet complete).
2. Count the **total tickets** among eligible processes.
3. Draw a **random winning ticket** using `rand() % totalTickets`.
4. Find which process holds the winning ticket by **scanning cumulatively**.
5. Run the winning process for `min(quantum, remaining burst)` time units.
6. Repeat until **all processes are complete**.
7. Print the results.

> `srand(42)` is used to fix the random seed for consistent results across runs.

---

## 🧪 Test Input

| Process | Arrival Time | Burst Time | Tickets |
|---------|-------------|------------|---------|
| P1      | 0           | 8          | 4       |
| P2      | 1           | 4          | 2       |
| P3      | 2           | 9          | 1       |
| P4      | 3           | 5          | 3       |

- **Quantum:** 3

---

## 📊 Expected Output

```
ID    ARRIVAL_TIME  BURST  TICKETS  COMPLESION  TAT  RESPONSE
P1    0             8      4        8           8    0
P2    1             4      2        17          16   12
P3    2             9      1        26          24   15
P4    3             5      3        13          10   5

average turn-around time: 14.50
Avg response-time: 8.00
```

---

## 🚀 How to Run

### Step 1 - Clone the repository
```bash
git clone https://github.com/your-username/lottery-scheduling.git
cd lottery-scheduling
```

### Step 2 - Compile
```bash
g++ lottery.cpp -o lottery
```

### Step 3 - Run
```bash
./lottery        # Linux / Mac
.\lottery.exe    # Windows
```

---

## 🛠️ Built With

- Language: **C++**
- Compiler: **g++**
- Standard: **C++11 or above**

---

## ⚠️ Note on Output Difference

The output may slightly differ between **Windows** and **Linux** due to different implementations of `rand()`. This is expected behavior — the scheduling logic is correct on both platforms.

---

## 👨‍💻 Author

- **Name:** Tanmoy
- **Institution:** United International University (UIU)
- **Course:** Operating Systems / CPU Scheduling

---

## 📜 License

This project is for **educational purposes only**.  
Plagiarism of any kind will result in zero marks for all involved parties.
