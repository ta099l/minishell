# 🖥️ Unix Mini Shell (C)

A custom **Unix-like shell** built in C as part of the 42 curriculum.
This project replicates core shell behavior, including command execution, piping, redirection, and built-in commands.

---

## 🚀 Features

* 🧠 Command parsing and tokenization
* ⚙️ Execution of external programs using `fork` and `execve`
* 🔗 Pipe handling (`|`) for inter-process communication
* 📂 Input/output redirection (`>`, `<`, `>>`)
* 🏠 Built-in commands:

  * `cd`
  * `echo`
  * `pwd`
  * `export`
  * `unset`
  * `exit`
* 🧹 Memory management and error handling
* 🔁 Environment variable handling

---

## 🛠️ Tech Stack

* **Language:** C
* **Concepts:**

  * Processes & system calls
  * File descriptors
  * Pipes & redirection
  * Memory management
  * Parsing & tokenization

---

## ⚙️ How It Works

1. ⌨️ Read user input from terminal
2. 🔍 Parse the command into tokens
3. 🧠 Identify command type (built-in vs external)
4. ⚙️ Create processes using `fork()`
5. 🔗 Set up pipes and redirections
6. 🚀 Execute commands using `execve()`
7. 🔄 Wait for child processes to finish

---

## ▶️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/minishell.git
cd minishell
```

### 2. Compile

```bash
make
```

### 3. Run

```bash
./minishell
```

---

## 💻 Example Usage

```bash
minishell$ ls -l | grep .c > files.txt
minishell$ echo "Hello World"
minishell$ cd ..
minishell$ pwd
```

---

## ⚠️ Challenges & Learning

* Managing multiple processes and synchronization
* Handling file descriptors correctly
* Preventing memory leaks
* Implementing a robust parser
* Replicating real shell behavior

---

## 📌 What I Learned

* Deep understanding of **Unix system calls**
* Process creation and management
* Inter-process communication (pipes)
* Low-level memory handling in C
* Debugging complex system-level programs

---

## ⭐ Why This Project Matters

This project demonstrates:

* Strong **systems programming skills**
* Ability to work with **low-level OS concepts**
* Understanding of how real shells work internally
* Clean handling of **processes, pipes, and memory**

---
