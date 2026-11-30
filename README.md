# ⚽ Java OOP - Soccer League System

> A Java Object-Oriented Programming project that simulates a simple soccer league system.

---

## 🧪 How points and standings are calculated

Run [`Schedule.java`](src/soccerleaguesystem/Schedule.java) to simulate three matches across six teams. Each goal belongs to the team whose roster contains its scorer. A win earns three points, a draw earns one point per team, and a loss earns zero. The table sorts by points, with teams on equal points appearing in insertion order.

| Fixture | Score | Points earned |
|---|---|---|
| Team 1 vs Team 2 | 2–1 | 3 and 0 |
| Team 3 vs Team 4 | 0–2 | 0 and 3 |
| Team 5 vs Team 6 | 1–1 | 1 and 1 |

The console also prints each scorer and the minute of the goal. To try a different result, edit the goals in `Schedule.main()` and rerun the demo.

---

## 📌 Project Overview

The system manages soccer teams, players, matches, and goals using Java OOP concepts.

It allows the system to:

- Manage teams and their players.
- Manage matches between teams.
- Record goals and the players who scored them.
- Calculate team goals and points.
- Rank teams based on their points.
- Display the league results table.
- Display detailed information about matches and goals.

---

## ✨ Features

- 👤 Manage players and their information.
- 🏆 Manage teams and their players.
- ⚽ Manage matches between teams.
- 🥅 Record goals and goal scorers.
- 📊 Calculate team goals and points.
- 🏅 Rank teams based on their points.
- 📋 Display the league results table.
- 🔎 Display detailed match and goal information.

---

## 🧩 Classes

### 👤 **`Player`**

Represents a player in the soccer league.

**Attributes:**

- `playerId` — Player ID
- `name` — Player name
- `position` — Player position

---

### 🏆 **`Team`**

Represents a soccer team.

**Attributes:**

- `teamId` — Team ID
- `teamName` — Team name
- `totalGoals` — Total goals scored
- `points` — Team points
- `players` — List of players

---

### ⚽ **`Goal`**

Represents a goal scored during a match.

**Attributes:**

- `matchId` — Match identifier
- `scorer` — Player who scored
- `minute` — Minute when the goal was scored

---

### 🥅 **`Match`**

Represents a match between two teams.

**Attributes:**

- `matchId` — Match ID
- `homeTeam` — Home team
- `awayTeam` — Away team
- `goals` — List of goals

---

### 📅 **`Schedule`**

Manages the soccer league schedule.

**Responsibilities:**

- Store all teams.
- Store all matches.
- Update team statistics.
- Calculate team points.
- Rank teams.
- Display the results table.
- Display match details.

---

## 🔗 Class Relationships

```text
Schedule
   │
   ├── ArrayList<Team>
   │        │
   │        └── ArrayList<Player>
   │
   └── ArrayList<Match>
            │
            ├── Home Team
            ├── Away Team
            └── ArrayList<Goal>
                       │
                       └── Player (Scorer)
```

The project demonstrates relationships between objects through class attributes and `ArrayList` collections.

---

## 🧠 OOP Concepts Demonstrated

- Classes and Objects
- Encapsulation
- Composition
- Constructors
- Getters and Setters
- Methods
- `ArrayList` Collections
- Object Relationships

---

## 🛠️ Technologies Used

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ%20IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## 🏗️ Project Structure

The project contains exactly five Java classes:

```text
src/
└── soccerleaguesystem/
    ├── Player.java
    ├── Team.java
    ├── Goal.java
    ├── Match.java
    └── Schedule.java
```

---

## 📊 Example Output

```text
===== Soccer League Results =====

Team 1 - Goals: 2 - Points: 3
Team 4 - Goals: 2 - Points: 3
Team 5 - Goals: 1 - Points: 1
Team 6 - Goals: 1 - Points: 1
Team 2 - Goals: 1 - Points: 0
Team 3 - Goals: 0 - Points: 0

Team 1 vs Team 2
Player 1 - Minute: 20
Player 1 - Minute: 45
Player 3 - Minute: 70
```

---

## ▶️ How to Run

1. Open the project in IntelliJ IDEA.
2. Open `Schedule.java`.
3. Run the `main()` method.
4. The league results and match details will be displayed in the console.

---

## 🎯 Learning Objective

The purpose of this project is to strengthen practical understanding of **Java Object-Oriented Programming** by building a simple soccer league management system.

The project provides practical experience with:

- Designing classes and objects.
- Applying encapsulation and composition.
- Creating relationships between objects.
- Managing collections using `ArrayList`.
- Calculating and updating team statistics.
- Implementing methods for object interaction.

---

## 👨‍💻 Developer

**[Ahmed Gaber](https://github.com/SymbianDevAhmed)**
