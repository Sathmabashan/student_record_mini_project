# Student Database (C)

This is a console-based student database written in C. It uses a linked list in memory to handle student records and saves everything to a local text file (`studentdata.txt`) so your data stays intact between runs.

Each record stores three fields: **Roll Number**, **Name**, and **Percentage**.

## What it can do

* **Add (`A`/`a`)** — Insert a new student entry into the list.
* **Show (`S`/`s`)** — Print all stored records in a neat table.
* **Delete (`D`/`d`)** — Remove a student either by roll number or by name.
* **Modify (`M`/`m`)** — Search for a record and update the roll number, name, or percentage.
* **Sort (`T`/`t`)** — Reorder the list by name or by percentage.
* **Save (`V`/`v`)** — Write the current records to `studentdata.txt`.
* **Exit (`E`/`e`)** — Prompt to either save and quit, or quit without saving changes.

On startup, the program automatically checks for `studentdata.txt` and loads any existing records into memory.

## Console Menu

```text
    **** STUDENT RECORD MENU ****
  *--------------------------------*
  | A/a |     Add New Record       |
  +--------------------------------+
  | D/d |     Delete a Record      |
  | S/s |     Show the List        |
  | M/m |     Modify a Record      |
  | V/v |     Save                 |
  | T/t |     Sort the List        |
  | E/e |     Exit                 |
  +--------------------------------+
  Enter Your Choice:
```

## Project Files

| File | Purpose |
| :--- | :--- |
| `main.c` | Starts the program, loads saved data, and runs the menu loop |
| `stud_add.c` | Creates and appends new student nodes |
| `stud_show.c` | Formats and prints the full record list |
| `stud_del.c` | Handles deletion by roll number or name |
| `stud_mod.c` | Searches and edits existing student entries |
| `stud_sort.c` | Sorts the list alphabetically or by percentage |
| `stud_load.c` | Reads saved records from `studentdata.txt` |
| `stud_save.c` | Writes the linked list back to `studentdata.txt` |
| `stud_exit.c` | Manages exit confirmation (save vs. discard) |

## How to Build & Run

Make sure you have `gcc` installed, then compile all source files together:

```bash
gcc main.c stud_add.c stud_show.c stud_del.c stud_mod.c stud_sort.c stud_load.c stud_save.c stud_exit.c -o student_db
```

Launch the executable:

```bash
./student_db
```

## Repository Hygiene

Keep object files, swap files, and compiled binaries out of commits by adding a `.gitignore`:

```text
*.o
*.swp
.nfs*
student_db
exe
```
