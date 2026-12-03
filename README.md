# 🏆 Sports Tournament Management System

## 📌 Project Title

**Sports Tournament Management System**

A menu-driven C program designed to manage teams, players, matches, results, tournament standings, and records in an organized and reliable manner.

---

## 👥 Team Details

**Team Name:** Team Mavericks  
**Batch:** 16  
**Course:** B.Tech CSE  
**Institution:** UPES, Dehradun  

### Team Members

- Kanika Saini
- Ayushi Kumawat
- Sahil Patel

---

## 📖 Problem Statement

Managing a college sports tournament manually can become difficult and error-prone. Team information may be stored in notebooks, match schedules in different places, and scores on separate records. Tournament coordinators may also need to calculate standings manually.

This creates several problems:

- Team, player, and match information is scattered.
- Tournament points and standings have to be calculated manually.
- Invalid entries, such as duplicate IDs or unregistered teams, may be accepted.
- Team size limits can be difficult to maintain manually.
- Match dates and results can contain errors.
- Tournament data may be lost if records are not stored properly.
- Searching for a particular team or player can be time-consuming.

The **Sports Tournament Management System** solves these problems by providing a single menu-driven C application where tournament information can be entered, validated, processed, searched, displayed, and permanently stored.

---

## 🎯 Project Objectives

The main objectives of this project are:

1. To develop a simple and efficient tournament management system using the C programming language.
2. To maintain organized records of teams, players, and matches.
3. To allow users to add and modify team information.
4. To register players under their respective teams.
5. To schedule matches between registered teams using valid dates.
6. To record match scores, winners, and player scores.
7. To automatically calculate team points and standings.
8. To provide searching and sorting facilities for tournament records.
9. To generate team-wise and match-wise reports.
10. To permanently save and retrieve tournament records using file handling.
11. To reduce errors through input validation and proper data management.

---

## ✨ Main Features

The system provides the following **10 main menu options**:

1. **Add / Modify Team Details**  
   Add new teams or modify information about an existing team.

2. **Register Players**  
   Register players under an existing team while maintaining the maximum team-size limit.

3. **Schedule Matches**  
   Schedule matches between two registered teams using dates in `DD-MM-YYYY` format.

4. **Record Match Results**  
   Enter team scores, determine the winning team, and optionally record individual player scores.

5. **Update Team Points and Standings**  
   Automatically recalculate matches played, wins, losses, and points.

6. **Display Team and Player Details**  
   Display all registered teams and players in an organized format.

7. **Search Team or Player**  
   Search for teams and players using their ID or name.

8. **Display Tournament Points Table**  
   Display teams ranked according to their tournament points and number of wins.

9. **Generate Reports**  
   Generate team-wise and match-wise tournament reports.

10. **Save / Retrieve Records**  
    Save tournament information into files and retrieve it when the program is opened again.

---

# 🔄 Program Algorithm

## General Algorithm

**Step 1:** Start the program.

**Step 2:** Allocate memory for Team, Player, and Match records.

**Step 3:** Load previously saved tournament records from files, if available.

**Step 4:** Display the main menu.

**Step 5:** Ask the user to enter a menu choice.

**Step 6:** Perform the selected operation:

- Add or modify a team
- Register a player
- Schedule a match
- Record a result
- Update standings
- Display records
- Search records
- Display points table
- Generate reports
- Save or load records

**Step 7:** Validate the entered information before storing or processing it.

**Step 8:** After recording match results, recalculate the tournament standings.

**Step 9:** Return to the main menu and continue until the user selects **0 – Save and Exit**.

**Step 10:** Save all tournament records into files.

**Step 11:** Release dynamically allocated memory.

**Step 12:** End the program.

---

## 🧩 Pseudocode

```text
START

Initialize dynamic memory

IF saved records exist
    Load teams, players and matches
END IF

REPEAT

    Display Main Menu

    Read user choice

    SWITCH choice

        CASE 1:
            Add or modify team
            BREAK

        CASE 2:
            Register player under team
            BREAK

        CASE 3:
            Schedule match
            Validate teams and date
            BREAK

        CASE 4:
            Record match result
            Determine winner
            Update player scores if entered
            Recalculate standings
            BREAK

        CASE 5:
            Recalculate and display standings
            BREAK

        CASE 6:
            Display teams and players
            BREAK

        CASE 7:
            Search team or player
            BREAK

        CASE 8:
            Sort and display points table
            BREAK

        CASE 9:
            Generate team-wise or match-wise report
            BREAK

        CASE 10:
            Save or retrieve records
            BREAK

        CASE 0:
            Save all records
            Exit program

    END SWITCH

UNTIL choice = 0

Free dynamically allocated memory

STOP
```

---

# 🔁 Program Flow

```text
START
   ↓
Initialize Memory
   ↓
Load Saved Records
   ↓
Display Main Menu
   ↓
Select Operation
   ↓
Add Teams
   ↓
Register Players
   ↓
Schedule Matches
   ↓
Record Match Results
   ↓
Recalculate Points & Standings
   ↓
Display / Search / Generate Reports
   ↓
Save Records
   ↓
Exit
```

At every important step, the program performs validation for unique IDs, team-size limits, registered teams, valid dates, and valid menu choices.

---

# 🗂️ Data Structures Used

The project mainly uses three structures.

### 1. Team

Stores information such as:

- Team ID
- Team name
- Institution
- Captain
- Number of players
- Matches played
- Matches won
- Matches lost
- Points

### 2. Player

Stores:

- Player ID
- Player name
- Team ID
- Playing position
- Score

### 3. Match

Stores:

- Match ID
- Team 1 ID
- Team 2 ID
- Match date
- Scores
- Winner ID
- Match status

---

# 💻 C Programming Concepts Used

The project demonstrates several important C programming concepts:

### Structures

`struct Team`, `struct Player`, and `struct Match` are used to organize related tournament information.

### Arrays

Arrays of structures are used for storing multiple teams, players, and matches.

### Functions

The project is divided into different functions for operations such as adding teams, registering players, scheduling matches, recording results, searching, sorting, displaying records, and file handling.

### Pointers

Pointers are used to access records and work with dynamically allocated arrays.

### Dynamic Memory Allocation

The program uses:

```c
malloc()
realloc()
free()
```

Memory is allocated dynamically and expanded when additional records need to be stored.

### Strings

Character arrays and string functions are used for team names, player names, institutions, positions, and dates.

### Searching

Linear search is used to find teams, players, and matches using IDs or names.

### Sorting

**Selection Sort** is used to rank teams according to their points. If teams have equal points, the number of wins is used for ranking.

### Input Validation

The program validates:

- Unique team IDs
- Unique player IDs
- Unique match IDs
- Team-size limits
- Registered teams
- Valid menu choices
- Valid calendar dates
- Match scheduling conditions

### File Handling

Binary file handling is used to permanently save tournament information.

Functions used include:

```c
fopen()
fwrite()
fread()
fclose()
```

The program stores records in:

```text
teams.dat
players.dat
matches.dat
```

---

# 📊 Points and Ranking Logic

The tournament uses the following points system:

```text
Win = 2 Points
Loss = 0 Points
```

After match results are recorded, the program recalculates:

- Matches Played
- Matches Won
- Matches Lost
- Total Points

Teams are then ranked from highest to lowest points.

---

# 📁 Project Files

The C program is divided into three main files:

```text
tournament.h
sports_tournament.c
main.c
```

### `tournament.h`

Contains:

- Constants
- Structures
- Global declarations
- Function prototypes

### `sports_tournament.c`

Contains the implementation of:

- Team management
- Player management
- Match scheduling
- Match results
- Searching
- Sorting
- Reports
- Validation
- File handling

### `main.c`

Contains:

- Main menu
- Menu-driven program flow
- Calls to the required functions

---

# ⚙️ How to Compile and Run

## Requirements

A C compiler such as **GCC** is required.

### Step 1: Open Terminal

Navigate to the folder containing:

```text
main.c
sports_tournament.c
tournament.h
```

### Step 2: Compile

Run:

```bash
gcc main.c sports_tournament.c -o tournament
```

### Step 3: Execute

On Linux/macOS:

```bash
./tournament
```

On Windows:

```bash
tournament.exe
```

The Sports Tournament Management System menu will then appear.

---

# 🧪 Sample Test Cases

| Test Case | Test Input | Expected Output | Actual Output |
|---|---|---|---|
| 1 | Add a player to a full team | Player registration rejected because team is full | Player registration rejected |
| 2 | Schedule match with an unregistered team | Match should be rejected | Match rejected |
| 3 | Enter duplicate Team ID | Duplicate ID should be rejected | Duplicate Team ID rejected |
| 4 | Enter invalid date `31-02-2026` | Program should ask for a valid date again | Invalid date detected and input requested again |
| 5 | Search for a player who does not exist | "Player not found" message | Player not found message displayed |
| 6 | Save records, exit and reopen program | Previously stored records should be restored | Records successfully restored |

---

# 🛡️ Validation and Error Handling

The program includes validation to make the system more reliable.

It prevents:

- Duplicate IDs
- Players being registered under unknown teams
- More than the permitted number of players in a team
- Matches involving unregistered teams
- A team playing against itself
- Invalid calendar dates
- Duplicate match IDs
- Invalid menu selections
- Results being recorded more than once for the same match

This reduces incorrect tournament records and improves reliability.

---

# 💾 Data Persistence

The system stores tournament records using binary files.

```text
teams.dat
players.dat
matches.dat
```

When the program starts, existing records are loaded automatically if the files are available.

When the user exits the program, the records are saved so that tournament information is available the next time the application is executed.

---

# 🚀 Future Scope

The project can be further improved by adding:

- Edit and delete options for more records
- Automatic knockout fixture generation
- Top-scorer leaderboard
- Administrator login and password protection
- Graphical User Interface (GUI)
- More advanced tournament formats
- Improved statistical reports

---

# ✅ Conclusion

The **Sports Tournament Management System** provides a simple and organized solution for managing college sports tournaments.

Instead of maintaining scattered notebooks, match schedules, scores, and standings manually, the system keeps **Team, Player, and Match records together in one C-based application**.

The project demonstrates practical implementation of important C programming concepts including **structures, arrays, strings, functions, pointers, dynamic memory allocation, searching, sorting, validation, and file handling**.

The final system provides **10 menu-driven operations, 3 linked record types, and persistent file storage**, creating a reliable and validated tournament management solution.

---

## 👨‍💻 Developed By

**Team Mavericks**

- Kanika Saini
- Ayushi Kumawat
- Sahil Patel

**B.Tech CSE – Batch 16**  
**UPES, Dehradun**

---

⭐ **Sports Tournament Management System — From scattered records to one reliable, validated and saved tournament record.**
