# ⚽ Soccer League System – Java

<p align="center">
  A Java console demo that calculates league standings from sample matches and goals.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/IntelliJ IDEA-C71A36?style=for-the-badge" alt="IntelliJ IDEA"/>
  <img src="https://img.shields.io/badge/OOP-Object--Oriented_Programming-3776AB?style=for-the-badge" alt="OOP Object--Oriented_Programming"/>
</p>

---

## 📌 About the Project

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

## ✨ Key Features

- 📋 Model teams, players, matches, and goals.
- ⚙️ Award points based on match results.
- 📊 Print the standings and match details.

---

## 🚀 First demo

Run [`Schedule.java`](src/soccerleaguesystem/Schedule.java) to simulate three matches across six teams. Each goal belongs to the team whose roster contains its scorer. A win earns three points, a draw earns one point per team, and a loss earns zero. The table sorts by points, with teams on equal points appearing in insertion order.

| Fixture | Score | Points earned |
|---|---|---|
| Team 1 vs Team 2 | 2–1 | 3 and 0 |
| Team 3 vs Team 4 | 0–2 | 0 and 3 |
| Team 5 vs Team 6 | 1–1 | 1 and 1 |

The console also prints each scorer and the minute of the goal. To try a different result, edit the goals in `Schedule.main()` and rerun the demo.

---

## 🧠 OOP Concepts Applied

- Classes and Objects
- Encapsulation
- Composition
- Constructors
- Getters and Setters
- Methods
- `ArrayList` Collections
- Object Relationships

---

## 🛠️ Technologies & Tools

<p align="center">
  <img src="https://img.shields.io/badge/IntelliJ IDEA-1B6AC6?style=for-the-badge" alt="IntelliJ IDEA"/>
  <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"/>
</p>

The project can be run directly from IntelliJ IDEA.

---

## 📂 Project Structure

```text
SoccerLeagueSystem/
├── src/soccerleaguesystem/
│   ├── Player.java
│   ├── Team.java
│   ├── Goal.java
│   ├── Match.java
│   └── Schedule.java
└── README.md
```

---

## ▶️ How to Run

### Prerequisites

- A JDK configured in IntelliJ IDEA

### Run in IntelliJ IDEA

1. Clone or download the repository and open its root folder in IntelliJ IDEA.
2. Mark `src` as a Sources Root if needed.
3. Run [`Schedule.java`](src/soccerleaguesystem/Schedule.java) and review the output in the console.

---

## 🎯 Learning Objectives

- Use object relationships and collections to turn match events into team statistics.

---

## 👨‍💻 Developer

**[Ahmed Gaber](https://github.com/SymbianDevAhmed)**
