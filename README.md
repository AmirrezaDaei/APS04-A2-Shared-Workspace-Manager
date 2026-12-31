# Shared Workspace Manager

A command-line C++ program for managing a shared study space (such as a faculty workspace). It reads tables and students from CSV files, recommends tables to incoming students based on their friendships and enemies, manages seat reservations and waiting queues, and handles students leaving or swapping seats.

## Purpose

The goal of this project is to practice top-down program design and implementation of a small management system. The program models:

- **Tables** placed in a workspace, each with a location, capacity, and type (near a window, near the door, or in the middle).
- **Students** who enter the workspace, reserve a table, wait in a queue if their chosen table is full, leave the workspace, or switch seats with their friend.

Table recommendations are personalized: a student prefers tables far from their enemy and close to their friend, with a bonus depending on the table type.

## Features

- Reads table and student data from CSV files given as command-line arguments.
- Recommends and ranks tables for a student using a Manhattan-distance-based score.
- Reserves a specific table or automatically picks the best table for a student.
- Places a student in an unlimited waiting queue when the requested table is full.
- Replaces a departing student with their friend in the waiting queue if present, otherwise with the first student in the queue.
- Swaps the seats of a student and their friend.
- Displays table information, including seated students (sorted alphabetically), remaining capacity, and waiting queue length.
- Displays all tables sorted by priority after a student enters.

## Project Structure

```
.
├── manager.cpp   # Complete implementation of the shared workspace manager
└── README.md     # Project documentation
```

## Building and Running

Compile the program with a C++ compiler (C++11 or newer):

```bash
g++ -std=c++11 -O2 -o SiteManager.out manager.cpp
```

Run the program by passing the path to the tables CSV file first and the path to the students CSV file second:

```bash
./SiteManager.out <path/to/tables/file> <path/to/students/file>
```

## Input File Formats

Both input files are comma-separated values (CSV) files with a header row. The first line of each file is ignored by the program.

### Tables File

Columns (in order):

| Column     | Description                              | Type    |
|------------|------------------------------------------|---------|
| `Id`       | Table identifier (positive integer)      | Integer |
| `x`        | Longitudinal coordinate                  | Integer |
| `y`        | Latitudinal coordinate                   | Integer |
| `capacity` | Number of seats at the table             | Integer |
| `type`     | Table type: `window`, `door`, `middle`   | String  |

Example:

```csv
Id,x,y,capacity,type
1,2,3,4,window
2,4,5,8,door
7,12,6,1,middle
```

Each table type contributes a different score bonus:

| Type     | Bonus |
|----------|-------|
| `window` | 6     |
| `door`   | 4     |
| `middle` | 2     |

### Students File

Columns (in order):

| Column      | Description                                  | Type    |
|-------------|----------------------------------------------|---------|
| `id`        | Student identifier                           | Integer |
| `name`      | Student name                                 | String  |
| `friend_id` | Identifier of the student's friend           | Integer |
| `enemy_id`  | Identifier of the student's enemy            | Integer  |

Example:

```csv
id,name,friend_id,enemy_id
1,Paria,2,4
4,Parsa,2,1
2,Mehrad,4,1
```

Notes:

- Friendships and enmities are **not necessarily mutual**.
- Every student has exactly one friend and one enemy, neither of whom is the student themself, and they are two different people.
- CSV data is guaranteed to match the described format.

## Commands

The program reads commands from standard input until EOF. Each command is given on a separate line.

### `show_table_info <Table_ID>`

Shows information about the given table:

- Table ID
- Names of students currently seated, sorted alphabetically
- Remaining capacity
- Number of students in the waiting queue

Example:

```
> show_table_info 1
Table ID: 1
People at the table: Mehrad, Paria, Parsa
Table remaining capacity: 1
Waiting queue length: 0
```

### `enter <Student_ID>`

Computes the priority score of every table for the given student and prints all tables in descending order of priority. For each table it prints its ID, remaining capacity, and waiting queue length.

Tables with equal scores are ordered by smaller table ID first.

Example:

```
> enter 1
Table 1: 4 0
Table 2: 8 0
Table 7: 0 1
```

### `reserve_table <Student_ID> [Table_ID]`

Reserves a table for a student.

- If `Table_ID` is provided, the student tries to reserve that table.
- If `Table_ID` is omitted, the program selects the best-scoring table for that student (regardless of whether that table has free capacity or not).
- If the table has free capacity, the student sits there and the capacity decreases.
- If the table is full, the student is added to that table's unlimited waiting queue.

Example:

```
> reserve_table 1 2
Paria enters the waiting queue of table 2

> reserve_table 1
Paria sits at table 1
```

This command does not have to be preceded by `enter` for the same student.

### `exit <Student_ID>`

Removes a student from their table and prints a departure message.

- If the table's waiting queue is non-empty, the student's friend is seated in the freed spot if present in the queue; otherwise the first student in the queue is seated.
- If the queue is empty, the table's remaining capacity is increased by one.

Example:

```
> exit 1
Paria exits!
```

### `switch <Student_ID>`

Swaps the seats of a student and their friend. Both students are guaranteed to be seated at tables.

Example:

```
> switch 1
Paria switches seats with Mehrad!
```

## Table Priority Calculation

Each table receives a score for a given student:

```
Score = Distance_To_Enemy - Distance_To_Friend + Type_Bonus
```

- `Distance_To_Friend` and `Distance_To_Enemy` are Manhattan distances from the table to the table where the student's friend/enemy is seated:
  `Distance = |x2 - x1| + |y2 - y1|`
- If the friend or enemy is not seated at any table, the corresponding distance is treated as `0`.
- Students in waiting queues are not considered when calculating priority.
- The table with the highest score has the highest priority.
- If two tables have the same score, the table with the smaller ID has higher priority.

## Example Session

Input:

```
enter 1
reserve_table 4 7
enter 2
reserve_table 2
show_table_info 7
exit 4
show_table_info 7
```

Output:

```
Table 1: 4 0
Table 2: 8 0
Table 7: 0 1
...
```

## Behavior Notes

- Table capacity decreases when a student sits and increases when a student exits with an empty queue.
- The score of each table is stored on the table object and updated whenever `enter` is executed or a best table is chosen for `reserve_table` without a table ID.
- Student IDs and table IDs given in valid commands are guaranteed to exist in the input files.
- Table seating is stored as student names sorted when displayed, while queues store student IDs in arrival order.
