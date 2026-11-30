
# ⚽ Soccer League System – Java

<p align="center">
  A Java application demonstrating object-oriented design, football league simulation, match statistics, goal tracking, and team ranking through a console-based interface.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21"/>
  <img src="https://img.shields.io/badge/OOP-Object--Oriented_Programming-3776AB?style=for-the-badge" alt="OOP"/>
  <img src="https://img.shields.io/badge/Domain-Sports_Management-2E7D32?style=for-the-badge" alt="Sports Management"/>
  <img src="https://img.shields.io/badge/Interface-Console-1F4E78?style=for-the-badge" alt="Console"/>
</p>

---

## 📌 About the Project

The **Soccer League System** is a Java project developed to practise Object-Oriented Programming (OOP), object relationships, collection management, sorting algorithms, and business logic through a simulated football league.

The application models teams, players, matches, and goals using interconnected Java classes.

The system processes recorded match events to determine match results, calculate team statistics, assign league points, rank teams, and display detailed match information.

The current implementation executes a predefined league scenario through a console-based application using in-memory data collections.

---

## ✨ Key Features

- 👤 **Player Management** — Represent players with unique identifiers, names, and playing positions.
- 🏆 **Team Management** — Represent football teams and maintain their associated player collections.
- 📅 **Match Management** — Create and store matches between home and away teams.
- ⚽ **Goal Recording** — Associate goals with matches, scorers, and scoring minutes.
- 📊 **Match Statistics** — Determine goals scored by each team using player membership.
- 🎯 **Points Calculation** — Assign league points according to match outcomes.
- 🏅 **Team Ranking** — Sort teams in descending order according to accumulated points.
- 📋 **League Results Table** — Display ranked teams, total goals, and points.
- 🔍 **Match Details** — Display participating teams, goal scorers, and scoring minutes.
- 💻 **Console Demonstration** — Execute a predefined football league scenario automatically.

---

## 🧠 OOP & Java Concepts Applied

| Concept | Description |
|---|---|
| **Classes and Objects** | Represent players, teams, matches, goals, and league schedules as Java objects. |
| **Encapsulation** | Store object attributes in private fields and provide access through getters and setters. |
| **Constructors** | Initialise objects with their required attributes. |
| **Association** | Establish relationships between matches, teams, goals, and players. |
| **Aggregation** | Maintain collections of existing player, team, match, and goal objects. |
| **Collections** | Manage dynamic object collections using `ArrayList`. |
| **Generics** | Define collection element types such as `ArrayList<Player>` and `ArrayList<Match>`. |
| **Lambda Expressions** | Define comparison logic for ranking teams. |
| **Sorting** | Use `ArrayList.sort()` to arrange teams by accumulated points. |
| **Conditional Logic** | Determine match outcomes and allocate league points. |
| **Iteration** | Traverse teams, matches, players, and goals using enhanced `for` loops. |
| **Business Logic** | Implement football scoring rules and league statistics. |

---

## 🛠️ Technologies & Tools

<p align="center">
  <img src="https://img.shields.io/badge/IntelliJ_IDEA-IDE-000000?style=for-the-badge&logo=intellijidea&logoColor=white" alt="IntelliJ IDEA"/>
  <img src="https://img.shields.io/badge/Eclipse_Temurin-JDK_21-2C2255?style=for-the-badge&logo=eclipseadoptium&logoColor=white" alt="Eclipse Temurin"/>
  <img src="https://img.shields.io/badge/Java-Collections_Framework-5382A1?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java Collections Framework"/>
  <img src="https://img.shields.io/badge/Git-Version_Control-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>

The project uses Java 21 and the standard Java Collections Framework.

The repository includes IntelliJ IDEA project configuration files and is configured to use Eclipse Temurin JDK 21.

No external application dependencies, database configuration, Maven, or Gradle are required.

---

## 📂 Project Structure

```text
SoccerLeagueSystem/
├── .idea/
├── src/
│   └── soccerleaguesystem/
│       ├── Player.java
│       ├── Team.java
│       ├── Goal.java
│       ├── Match.java
│       ├── Schedule.java
│       └── MainBackup.txt
├── .gitignore
├── SoccerLeagueSystem.iml
├── Task1_Lec02.pdf
└── README.md
```

### Class Responsibilities

| Class | Responsibility |
|---|---|
| [`Player`](src/soccerleaguesystem/Player.java) | Represents an individual football player with an ID, name, and playing position. |
| [`Team`](src/soccerleaguesystem/Team.java) | Maintains team information, players, total goals, and accumulated league points. |
| [`Goal`](src/soccerleaguesystem/Goal.java) | Represents a recorded goal with a match ID, scorer, and scoring minute. |
| [`Match`](src/soccerleaguesystem/Match.java) | Represents a fixture between two teams and maintains its recorded goals. |
| [`Schedule`](src/soccerleaguesystem/Schedule.java) | Application entry point responsible for league coordination, statistics, ranking, and result display. |

---

## 🔗 System Architecture

```mermaid
classDiagram
    direction TB
    Schedule --> Team : manages
    Schedule --> Match : manages
    Team --> Player : contains
    Match --> Team : home and away
    Match --> Goal : records
    Goal --> Player : scorer
```

The application follows an object-oriented domain model in which individual classes represent different entities within a football league.

The `Schedule` class coordinates teams and matches, while each match maintains references to its participating teams and recorded goals.

Goal scorers are associated with existing player objects, allowing the system to determine which team scored each goal.

### Object Relationships

| Source | Target | Relationship |
|---|---|---|
| `Schedule` | `Team` | Maintains a collection of teams. |
| `Schedule` | `Match` | Maintains a collection of matches. |
| `Team` | `Player` | Maintains a collection of players. |
| `Match` | `Team` | References a home team and an away team. |
| `Match` | `Goal` | Maintains a collection of recorded goals. |
| `Goal` | `Player` | References the player who scored the goal. |

---

## 🗃️ Domain Model

### Player

Represents a football player.

| Attribute | Type | Description |
|---|---|---|
| `playerId` | `int` | Player identifier. |
| `name` | `String` | Player name. |
| `position` | `String` | Playing position. |

### Team

Represents a football team and its accumulated statistics.

| Attribute | Type | Description |
|---|---|---|
| `teamId` | `int` | Team identifier. |
| `teamName` | `String` | Team name. |
| `totalGoals` | `int` | Total goals scored by the team. |
| `points` | `int` | Accumulated league points. |
| `players` | `ArrayList<Player>` | Players associated with the team. |

Each team is initialised with zero goals, zero points, and an empty player collection.

### Goal

Represents a recorded scoring event.

| Attribute | Type | Description |
|---|---|---|
| `matchId` | `int` | Associated match identifier. |
| `scorer` | `Player` | Player who scored the goal. |
| `minute` | `int` | Recorded scoring minute. |

### Match

Represents a fixture between two teams.

| Attribute | Type | Description |
|---|---|---|
| `matchId` | `int` | Match identifier. |
| `homeTeam` | `Team` | Home team reference. |
| `awayTeam` | `Team` | Away team reference. |
| `goals` | `ArrayList<Goal>` | Recorded goals within the match. |

### Schedule

Coordinates league operations.

| Attribute | Type | Description |
|---|---|---|
| `teams` | `ArrayList<Team>` | Registered league teams. |
| `matches` | `ArrayList<Match>` | Registered league matches. |

---

## ⚙️ Core Application Logic

### 1. Team and Player Registration

Teams and players are created as Java objects.

```java
Team team1 = new Team(1, "Team 1");

Player player1 = new Player(1, "Player 1", "Forward");
Player player2 = new Player(2, "Player 2", "Midfielder");

team1.addPlayer(player1);
team1.addPlayer(player2);

schedule.addTeam(team1);
```

Each team maintains its associated players using an `ArrayList<Player>`.

### 2. Match Creation

Matches are created by associating two existing team objects.

```java
Match match1 = new Match(1, team1, team2);

schedule.addMatch(match1);
```

The home and away teams are stored as object references.

### 3. Goal Recording

Each goal contains a match identifier, a scorer, and the minute in which it was scored.

```java
Goal goal1 = new Goal(1, player1, 20);
Goal goal2 = new Goal(1, player1, 45);
Goal goal3 = new Goal(1, player3, 70);

match1.addGoal(goal1);
match1.addGoal(goal2);
match1.addGoal(goal3);
```

The match maintains its goals in an `ArrayList<Goal>`.

### 4. Match Score Calculation

The application determines which team scored each goal by checking whether the scorer belongs to the home or away team's player collection.

```java
for (Goal goal : match.getGoals()) {

    Player scorer = goal.getScorer();

    if (match.getHomeTeam().getPlayers().contains(scorer)) {
        homeGoals++;
    } else if (match.getAwayTeam().getPlayers().contains(scorer)) {
        awayGoals++;
    }
}
```

The calculated goals are subsequently added to each team's accumulated goal statistics.

### 5. League Points Calculation

The application uses the following league scoring rules:

| Match Outcome | Points Awarded |
|---|:---:|
| Win | 3 |
| Draw | 1 |
| Loss | 0 |

The system compares the number of goals scored by the home and away teams.

```mermaid
graph TD
    A["Calculate Match Score"] --> B{"Compare Goals"}
    B -->|Home Wins| C["Home Team +3 Points"]
    B -->|Away Wins| D["Away Team +3 Points"]
    B -->|Draw| E["Both Teams +1 Point"]
    C --> F["Updated League Statistics"]
    D --> F
    E --> F
```

Each team's points are accumulated across the processed matches.

### 6. Team Ranking

Teams are ranked in descending order according to their accumulated league points.

```java
public ArrayList<Team> rankTeams() {

    ArrayList<Team> rankedTeams = new ArrayList<>(teams);

    rankedTeams.sort((team1, team2) ->
            Integer.compare(team2.getPoints(), team1.getPoints())
    );

    return rankedTeams;
}
```

The method creates a shallow copy of the original team collection before sorting, preserving the original collection order.

The current ranking implementation uses points as its only sorting criterion.

Teams with equal points retain their relative order from the original team collection.

---

## 🔄 Application Workflow

```mermaid
graph TD
    A["Start Application"] --> B["Create League Schedule"]
    B --> C["Create and Register Teams"]
    C --> D["Create and Assign Players"]
    D --> E["Create Matches"]
    E --> F["Record Goals"]
    F --> G["Calculate Team Statistics"]
    G --> H["Rank Teams by Points"]
    H --> I["Display League Results"]
    I --> J["Display Match Details"]
    J --> K["End Application"]
```

The entire demonstration executes automatically through the `main()` method of the `Schedule` class.

---

## 🏆 League Simulation Scenario

The predefined scenario contains the following entities:

| Entity | Count |
|---|---:|
| League Schedule | 1 |
| Teams | 6 |
| Players | 10 |
| Matches | 3 |
| Recorded Goals | 7 |

### Registered Teams & Players

| Team | Players |
|---|---|
| Team 1 | Player 1, Player 2 |
| Team 2 | Player 3, Player 4 |
| Team 3 | Player 5, Player 6 |
| Team 4 | Player 7, Player 8 |
| Team 5 | Player 9 |
| Team 6 | Player 10 |

### Match Results

| Match ID | Home Team | Score | Away Team | Outcome |
|---:|---|:---:|---|---|
| 1 | Team 1 | 2 – 1 | Team 2 | Home Win |
| 2 | Team 3 | 0 – 2 | Team 4 | Away Win |
| 3 | Team 5 | 1 – 1 | Team 6 | Draw |

### Goal Events

| Match ID | Scorer | Team | Minute |
|---:|---|---|---:|
| 1 | Player 1 | Team 1 | 20 |
| 1 | Player 1 | Team 1 | 45 |
| 1 | Player 3 | Team 2 | 70 |
| 2 | Player 7 | Team 4 | 30 |
| 2 | Player 8 | Team 4 | 65 |
| 3 | Player 9 | Team 5 | 25 |
| 3 | Player 10 | Team 6 | 80 |

---

## 📊 League Results

The application calculates the following results after processing all three matches once.

| Display Order | Team | Goals Scored | Points |
|:---:|---|---:|---:|
| 1 | Team 1 | 2 | 3 |
| 2 | Team 4 | 2 | 3 |
| 3 | Team 5 | 1 | 1 |
| 4 | Team 6 | 1 | 1 |
| 5 | Team 2 | 1 | 0 |
| 6 | Team 3 | 0 | 0 |

> The displayed order is determined by points only. The application does not implement goal difference or other league tie-breaking rules.

### League Summary

| Statistic | Value |
|---|---:|
| Matches Processed | 3 |
| Total Goals Scored | 7 |
| Home Wins | 1 |
| Away Wins | 1 |
| Draws | 1 |
| Total Points Awarded | 8 |
| Highest Individual Scorer | Player 1 |
| Goals by Highest Scorer | 2 |

These summary values are derived from the predefined scenario. The application does not currently generate a separate league summary report or individual top-scorer table.

---

## ▶️ How to Run

### Prerequisites

- Java Development Kit (JDK 21)
- IntelliJ IDEA or another Java-compatible IDE
- Git (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/SymbianDevAhmed/SoccerLeagueSystem.git
cd SoccerLeagueSystem
```

### 2. Configure the Project

1. Open the project directory in IntelliJ IDEA.
2. Set the Project SDK to JDK 21.
3. Ensure that `src` is marked as the Sources Root.
4. Allow IntelliJ IDEA to load the existing project configuration.

### 3. Run the Application

**Using IntelliJ IDEA**

1. Navigate to [`Schedule.java`](src/soccerleaguesystem/Schedule.java).
2. Run the `main()` method.
3. Review the league results and match details displayed in the console.

**Using the Command Line**

From the project root:

```bash
javac -d out src/soccerleaguesystem/*.java
java -cp out soccerleaguesystem.Schedule
```

The application runs automatically without requiring user input.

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
Team 3 vs Team 4
Player 7 - Minute: 30
Player 8 - Minute: 65
Team 5 vs Team 6
Player 9 - Minute: 25
Player 10 - Minute: 80
```

The output displays the league standings followed by the recorded goal events for each of the three predefined matches.

---

## 🧪 Suggested Manual Test Scenarios

The following scenarios can be used to verify the application's domain logic, match processing, team statistics, and ranking behaviour.

Additional scenarios can be created by modifying the predefined data or calling the relevant application methods.

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| TC-01 | Create a new team. | Goals and points are initialised to zero. |
| TC-02 | Add a player to a team. | Player appears in the team's player collection. |
| TC-03 | Register a team in the schedule. | Team appears in the schedule collection. |
| TC-04 | Create a match between two teams. | Home and away team references are stored correctly. |
| TC-05 | Record a goal in a match. | Goal appears in the match's goal collection. |
| TC-06 | Record a 2–1 home victory. | Home team receives 3 points; away team receives 0. |
| TC-07 | Record a 0–2 away victory. | Away team receives 3 points; home team receives 0. |
| TC-08 | Record a 1–1 draw. | Both teams receive 1 point. |
| TC-09 | Process a match without recorded goals. | Both teams receive 1 point under the current logic. |
| TC-10 | Record multiple goals by the same player. | Each valid goal contributes to the team's total. |
| TC-11 | Process multiple matches involving the same team once. | Team statistics accumulate across those matches. |
| TC-12 | Rank teams with different points. | Teams are sorted in descending points order. |
| TC-13 | Rank teams with equal points. | Their original relative order is preserved. |
| TC-14 | Display an existing match by ID. | Participating teams and recorded goals are displayed. |
| TC-15 | Display an unknown match ID. | An appropriate match-not-found message should be displayed. |
| TC-16 | Register duplicate team or match IDs. | Duplicate identifiers should be rejected. |
| TC-17 | Record a goal by a player outside both teams. | Invalid goal should be rejected. |
| TC-18 | Record a negative scoring minute. | Invalid goal data should be rejected. |
| TC-19 | Record a goal with a mismatched match ID. | Inconsistent goal data should be rejected. |
| TC-20 | Run statistics calculation twice for the same fixtures. | Previously processed goals and points should not be counted twice. |

### Known Behaviour & Coverage

| Test Cases | Current Implementation |
|---|---|
| TC-01 to TC-14 | Expected to behave as described based on source code analysis. |
| TC-15 | Unknown match IDs produce no match details or dedicated error message. |
| TC-16 | Duplicate IDs are not explicitly validated. |
| TC-17 | Goals from unrecognised scorers can be stored but are ignored during score calculation. |
| TC-18 | Scoring minutes are not explicitly validated. |
| TC-19 | A goal's match ID is not checked against its containing match. |
| TC-20 | Repeated statistics calculation can duplicate accumulated goals and points. |

These scenarios are proposed manual checks based on source code analysis and desired application behaviour.

They are not recorded test execution results.

---

## 📋 Project Scope

This project focuses on Java fundamentals, object-oriented domain modelling, collection management, and introductory sports management logic rather than a production-ready football league management platform.

### Current Limitations

- Uses predefined teams, players, matches, and goals.
- Stores all application data in memory.
- Does not include an interactive console menu.
- Does not include a database or persistent storage.
- Does not explicitly validate duplicate entity identifiers.
- Does not validate player membership when recording goals.
- Does not validate scoring minutes or matching goal identifiers.
- Matches do not maintain completion or processing status.
- Repeated calls to `updateTeamStatistics()` can count the same fixtures more than once.
- Team ranking is based exclusively on points.
- Does not track goals conceded, goal difference, wins, draws, or losses as separate team statistics.
- Does not implement automatic fixture generation.
- Does not include a graphical user interface.
- Does not include an automated test suite.

These limitations provide opportunities for further development and improved application reliability.

---

## 🚀 Future Improvements

- [x] Implement player and team models.
- [x] Implement match and goal recording.
- [x] Calculate team goals and league points.
- [x] Implement points-based team ranking.
- [x] Display league results and match details.
- [ ] Prevent duplicate entity identifiers.
- [ ] Validate player membership and goal information.
- [ ] Prevent repeated processing of the same match.
- [ ] Implement match completion status.
- [ ] Track matches played, wins, draws, and losses.
- [ ] Track goals conceded and goal difference.
- [ ] Implement additional league tie-breaking rules.
- [ ] Implement individual player scoring statistics.
- [ ] Generate fixtures automatically.
- [ ] Introduce an interactive management menu.
- [ ] Add persistent data storage.
- [ ] Implement automated unit tests using JUnit.

---

## 🎯 Learning Objectives

- Apply Java fundamentals to a football league management scenario.
- Design classes with clearly defined attributes and responsibilities.
- Implement encapsulation and object relationships.
- Understand associations and aggregation between domain entities.
- Manage dynamic collections using `ArrayList`.
- Work with object references and collection membership checks.
- Implement business rules for match outcomes and league scoring.
- Calculate and update accumulated team statistics.
- Use lambda expressions and comparators to sort objects.
- Understand the importance of data validation and consistency.
- Identify edge cases in statistical calculations.
- Design manual test scenarios for application business logic.
- Document software architecture and domain models.
- Work with IntelliJ IDEA and Git-based version control.

---

## 👨‍💻 Author

**[Ahmed Gaber](https://github.com/SymbianDevAhmed)**
