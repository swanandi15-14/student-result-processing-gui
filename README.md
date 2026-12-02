# Student Result Processing System (GUI)

A desktop Java application built using **Java Swing** and **File I/O** to enter student marks, automatically compute totals, CGPA, grades, and class rankings, and export formatted report cards to a text file.

---

## Features

* **Interactive Graphical User Interface (GUI):** Built with `JFrame`, `JTextField`, `JButton`, and `JTable` for smooth data entry and real-time result display.
* **Automated Result Calculation:**
  * Computes total marks across three subjects (out of 300).
  * Calculates **CGPA** (capped at 10.0) and assigns letter grades (`O`, `A+`, `A`, `B`, `C`, `F`).
* **Dynamic Class Ranking:** Automatically sorts students by total score in descending order and assigns ranks among classmates, properly handling tied scores.
* **Input Validation & Exception Handling:** Validates against empty fields, non-numeric entries, and out-of-range marks (must be between `0` and `100`).
* **Persistent File Export:** Saves formatted report cards for all entered students into `Student_Report_Cards.txt` using `BufferedWriter`.

---

## Technologies Used

* **Language:** Java (JDK 8 or higher)
* **GUI Framework:** Java Swing (`javax.swing`) & AWT (`java.awt`)
* **Data Structures:** `ArrayList` & `Comparator` (`java.util`)
* **File Handling:** `BufferedWriter` & `FileWriter` (`java.io`)

---

## Project Structure

```text
student-result-processing-gui/
├── StudentResultSystem.java   # Main source code (GUI, logic, ranking, file export)
├── Student_Report_Cards.txt   # Generated output file containing saved report cards
└── README.md                  # Project documentation
