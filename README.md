# To-Do List Manager in C

This project is a console-based To-Do List Manager written in C, designed to manage projects, main tasks, and subtasks efficiently using linked lists and queues.

---

## Features

- Create, select, and delete projects  
- Add, view, or delete main tasks  
- Add and remove subtasks  
- Mark tasks and subtasks as finished  
- Display finished or unfinished tasks  
- Uses linked lists and recursion for dynamic memory management  

---

## Structure Overview

- **Project** → contains a queue of tasks  
- **Task** → contains a stack of subtasks  
- **SubTask** → individual units under a main task  

---

## How to Run

1. Compile the program:
   ```bash
   gcc todo.c -o todo
