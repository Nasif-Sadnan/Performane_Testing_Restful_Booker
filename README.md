# 🚀 Restful Booker API — JMeter Load Testing Guide

This document walks through the complete process of running JMeter load tests against the **Restful Booker API** — from downloading and setting up JMeter, to executing tests at 5 different load levels (1000 → 5000 concurrent users) and generating HTML reports.

---

## 📋 Table of Contents

- [Prerequisites](#-prerequisites)
- [Step 1: Download & Set Up JMeter](#-step-1-download--set-up-jmeter)
- [Step 2: Launch JMeter](#-step-2-launch-jmeter)
- [Step 3: Navigate to the Test Plan Folder](#-step-3-navigate-to-the-test-plan-folder)
- [Step 4: Run Load Tests & Generate Reports](#-step-4-run-load-tests--generate-reports)
- [Output Structure](#-output-structure)
- [Troubleshooting](#-troubleshooting)
- [Notes](#-notes)

---

## ✅ Prerequisites

| Requirement | Details |
|---|---|
| **Java (JDK)** | JMeter requires Java 8+ installed (JDK 11 or higher recommended) |
| **Apache JMeter** | Will be downloaded in the steps below |
| **.jmx Test Plan Files** | `Restfull_Booker_T1000.jmx`, `T2000.jmx`, `T3000.jmx`, `T4000.jmx`, `T5000.jmx` |
| **CMD / Terminal Access** | Access to run commands from Windows CMD or PowerShell |

> 💡 **Check first:** Type `java -version` in CMD to confirm Java is installed.

---

## 📥 Step 1: Download & Set Up JMeter

1. Download the Apache JMeter ZIP file from the link below:

   🔗 **https://jmeter.apache.org/download_jmeter.cgi**

   > Download the `apache-jmeter-x.x.zip` file from the Binaries section.

2. **Extract** the downloaded ZIP file (right-click → Extract Here, or use any extraction tool).

3. After extraction, you'll get a folder like `apache-jmeter-5.6.3`.

---

## ▶️ Step 2: Launch JMeter

1. Go inside the extracted folder and open the **`bin`** folder:

   ```
   apache-jmeter-5.6.3 → bin
   ```

2. Inside the `bin` folder, find **`jmeter.bat`** and **double-click to run it**.

   ✅ This will open the JMeter GUI — confirming that JMeter is set up correctly.

   > ⚠️ Use GUI mode only to verify the setup. **Always run the actual load tests in CMD/Non-GUI mode** (see below), since running high-load tests in GUI mode can make JMeter itself slow down or crash.

---

## 📂 Step 3: Navigate to the Test Plan Folder

Go to the folder where your `.jmx` test plan files are located and **open CMD** there:

- Navigate into the folder, type `cmd` in the address bar, and press **Enter** — this opens CMD directly at that location.

> 🗂️ Make sure this folder contains all files from `Restfull_Booker_T1000.jmx` through `Restfull_Booker_T5000.jmx`, and that the `jmeter` command is available on PATH (or use the full path to the `bin` folder).

---

## 🧪 Step 4: Run Load Tests & Generate Reports

For each thread level, you need to run **two commands**:
1. First command → runs the test and generates a `.jtl` result file
2. Second command → generates an HTML dashboard report from that `.jtl` file

### 🔹 Thread-1000

```bash
jmeter -n -t Restfull_Booker_T1000.jmx -l report\Restfull_Booker_T1000.jtl
jmeter -g report\Restfull_Booker_T1000.jtl -o report\Restfull_Booker_T1000.html
```

### 🔹 Thread-2000

```bash
jmeter -n -t Restfull_Booker_T2000.jmx -l report\Restfull_Booker_T2000.jtl
jmeter -g report\Restfull_Booker_T2000.jtl -o report\Restfull_Booker_T2000.html
```

### 🔹 Thread-3000

```bash
jmeter -n -t Restfull_Booker_T3000.jmx -l report\Restfull_Booker_T3000.jtl
jmeter -g report\Restfull_Booker_T3000.jtl -o report\Restfull_Booker_T3000.html
```

### 🔹 Thread-4000

```bash
jmeter -n -t Restfull_Booker_T4000.jmx -l report\Restfull_Booker_T4000.jtl
jmeter -g report\Restfull_Booker_T4000.jtl -o report\Restfull_Booker_T4000.html
```

### 🔹 Thread-5000

```bash
jmeter -n -t Restfull_Booker_T5000.jmx -l report\Restfull_Booker_T5000.jtl
jmeter -g report\Restfull_Booker_T5000.jtl -o report\Restfull_Booker_T5000.html
```

> 📌 **Command flag reference:**
> | Flag | Meaning |
> |---|---|
> | `-n` | Run in Non-GUI mode (faster and more stable) |
> | `-t` | Which `.jmx` test plan file to run |
> | `-l` | Where to save the result (`.jtl`) file |
> | `-g` | Which `.jtl` file to generate the report from |
> | `-o` | Which folder to save the HTML report in |

⚠️ **Important:** The folder specified with `-o` (e.g., `report\Restfull_Booker_T1000.html`) **must not already exist** — JMeter will create it automatically. If the folder already exists and contains files, JMeter will throw an error. In that case, delete the existing folder and re-run, or generate the report under a new folder name.

---

## 📁 Output Structure

Once all commands run successfully, you'll end up with a folder structure like this:

```
project-folder/
│
├── Restfull_Booker_T1000.jmx
├── Restfull_Booker_T2000.jmx
├── Restfull_Booker_T3000.jmx
├── Restfull_Booker_T4000.jmx
├── Restfull_Booker_T5000.jmx
│
└── report/
    ├── Restfull_Booker_T1000.jtl
    ├── Restfull_Booker_T1000.html/     ← open index.html to view the dashboard
    ├── Restfull_Booker_T2000.jtl
    ├── Restfull_Booker_T2000.html/
    ├── Restfull_Booker_T3000.jtl
    ├── Restfull_Booker_T3000.html/
    ├── Restfull_Booker_T4000.jtl
    ├── Restfull_Booker_T4000.html/
    ├── Restfull_Booker_T5000.jtl
    └── Restfull_Booker_T5000.html/
```

Opening **`index.html`** inside each `.html` folder in a browser shows the full performance dashboard for that load level (response time, throughput, error %, graphs, etc.).

---

## 🛠️ Troubleshooting

| Issue | Likely Cause | Solution |
|---|---|---|
| `'jmeter' is not recognized as an internal or external command` | JMeter's `bin` folder isn't on PATH | Use the full path to the `bin` folder, e.g. `C:\apache-jmeter-5.6.3\bin\jmeter -n -t ...` |
| `Error generating the report: output folder ... must not exist` | The report folder already exists | Delete the old `report\...html` folder and re-run |
| Tests running very slowly | Test was launched in GUI mode | Always use the `-n` (Non-GUI) flag and run from CMD |
| `OutOfMemoryError` (at high thread counts, e.g. 4000/5000) | JMeter's default heap size is too low | Increase the `HEAP` variable in `bin/jmeter.bat` (e.g. `set HEAP=-Xms1g -Xmx4g`) |
| Java not found | JDK not installed or PATH not set | Install JDK and set the `JAVA_HOME` environment variable |

---

## 📝 Notes

- Each thread level (1000, 2000, 3000, 4000, 5000) is kept as a **separate `.jmx` file**, so each load level can be run and analyzed independently.
- Keep your internet connection **stable** while running the tests, since requests are being sent to the Restful Booker API.
- Don't start the next test until the current one finishes — running them simultaneously can affect each other's results.
- Once all load level reports are generated, the `statistics.json` files (found inside each `.html` report folder) can be used to build a combined performance comparison report.

---

## 🖼️ Screenshots
Thread-1000
<img width="1907" height="973" alt="image" src="https://github.com/user-attachments/assets/7dfaf861-6a76-4b90-a57d-88c31d82ae79" />

Thread-2000
<img width="1910" height="967" alt="image" src="https://github.com/user-attachments/assets/01e2b552-6b78-471d-80de-116662334d33" />

Thread-3000
<img width="1917" height="987" alt="image" src="https://github.com/user-attachments/assets/0386e6d5-42f2-4ace-8b0c-c4d1bb998624" />

Thread-4000
<img width="1917" height="983" alt="image" src="https://github.com/user-attachments/assets/6118869e-f74e-41ae-bfcb-e0c20e1848bb" />

Thread-5000
<img width="1897" height="987" alt="image" src="https://github.com/user-attachments/assets/8c55b744-c1fd-4b7a-b94b-6883edc5216a" />


## 📊 Performance Overview

A quick visual summary of how response time and throughput behaved across the five load levels tested (1,000 → 5,000 concurrent users).

**Response Time vs. Throughput across load levels:**

<img width="1043" height="507" alt="image" src="https://github.com/user-attachments/assets/9da14a29-c2f8-4657-9790-84b497d25228" />


**Mean response time by endpoint across load levels:**

<img width="966" height="480" alt="image" src="https://github.com/user-attachments/assets/048ffac8-f050-4c75-9144-6d5bd09434a5" />


> 📎 Full breakdown tables, per-endpoint stats, and error analysis are available in the detailed performance report (`Restful_Booker_Performance_Test_Report.docx`).

---

## 🙏 Acknowledgements

Special thanks to **[Ehsanul Alam Sabbir](https://www.linkedin.com/in/ehsanul-alam-sabbir/) Bhaiya** and **[Global Tech Assure](https://www.linkedin.com/company/global-tech-assure/posts/?feedView=all0)** for their support and guidance in putting together this load testing suite.

---

**Happy Load Testing! ⚡**
