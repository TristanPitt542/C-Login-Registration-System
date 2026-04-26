# Win32 C++ Login & Registration System

A lightweight, native Windows desktop application built using **C++** and the **Win32 API**. This project demonstrates the fundamentals of event-driven programming, window message handling, and user authentication.

---

## 🚀 Features
* **Native Windows UI:** Built using standard Win32 controls.
* **Secure Input:** Implements `ES_PASSWORD` styling for passwords.
* **Message-Driven Architecture:** Utilizes a custom `WndProc` to handle events.

## 🛠 Tech Stack
| Component | Technology |
| :--- | :--- |
| **Language** | C++ |
| **API** | Win32 (Windows API) |
| **IDE** | Visual Studio 2022 |

##  Technical Highlights
> **Note:** This project avoids high-level frameworks to focus on the core Windows OS architecture.

### The Message Loop
The application heart beats within a standard `GetMessage` loop, dispatching Win32 messages to a centralized `WndProc`.

### Window Handles (HWND)
Each UI element (buttons, text fields) is managed via its own `HWND`, demonstrating an understanding of parent-child window relationships in memory.

---

## 🏁 Getting Started
1. Clone the repository.
2. Open the `.sln` file in **Visual Studio**.
3. Build and run (Press `F5`).
