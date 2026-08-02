# Papal Conclave Simulation

A multithreaded Java simulation in which 135 cardinal threads participate
in alternating voting and discussion phases until one candidate receives
a two-thirds majority.

This project demonstrates Java concurrency, thread coordination,
object-oriented design, and simulation modelling.

## Key features

- 135 cardinals represented by independent Java threads
- Thread-safe voting and discussion phases
- Two-thirds majority requirement of 90 votes
- Randomly assigned influence and persuasibility attributes
- Dynamic preference changes between voting rounds
- Winner detection and coordinated thread shutdown
- No external libraries or frameworks required

## How the simulation works

1. Each cardinal initially votes for themselves.
2. All cardinal threads submit their votes.
3. The shared coordinator counts the votes.
4. If a candidate has at least 90 votes, the election ends.
5. Otherwise, the simulation enters a discussion phase.
6. Cardinals may support a leading candidate based on that candidate's
   influence and their own persuasibility.
7. A new voting round begins.
8. The process repeats until a candidate wins.

```text
Initialisation
      ↓
Voting phase
      ↓
Count votes
      ↓
Winner? ── Yes ──→ End election
      │
      No
      ↓
Discussion and persuasion
      ↓
Next voting round
```

## Architecture

### `PapalConclave`

The application entry point. It creates the shared `Conclave`, starts all
cardinal threads, waits for the election result, and performs a clean
shutdown.

### `Cardinal`

A `Runnable` representing one cardinal. Each cardinal has:

- A unique identifier
- An influence score
- A persuasibility score
- A current voting preference

During discussion, a cardinal may change preference based on the influence
of a leading candidate.

### `Conclave`

The shared coordinator responsible for:

- Vote collection
- Vote counting
- Phase transitions
- Discussion completion
- Winner detection
- Thread notification

Shared state is protected using Java's `synchronized`, `wait()`, and
`notifyAll()` mechanisms.

## Technologies and concepts

- Java
- Object-oriented programming
- Multithreading
- Monitor-style synchronization
- Shared-state coordination
- Randomised simulation
- Thread interruption and clean shutdown

## Requirements

- JDK 8 or newer
- Tested with Microsoft OpenJDK 25.0.4 LTS

Verify that Java is installed:

```powershell
java -version
javac -version
```

## Run on Windows

Open PowerShell in the project directory.

Compile:

```powershell
javac -Xlint:all PapalConclave.java
```

Run:

```powershell
java PapalConclave
```

## Run with the Bash build script

On Linux, macOS, WSL, or Git Bash:

```bash
chmod +x build.sh
./build.sh --run
```

To compile without immediately running:

```bash
./build.sh
```

## Example output

Because the simulation uses randomised attributes and decisions, every run
can produce a different winner and number of rounds.

```text
Papal Conclave Simulation Starting...
135 cardinals are entering the Sistine Chapel
Two-thirds majority required: 90 votes

=== Round 1 Results ===
----------------------
Leader: Cardinal 0 with 1 votes

Discussion phase completed. Starting next voting round...

=== Round 6 Results ===
----------------------
Leader: Cardinal 52 with 97 votes

==================================================
ELECTION DECIDED IN ROUND 6
Cardinal 52 received 97 votes (>= 90 required)
==================================================

Habemus Papam! Cardinal 52 has been elected the new Pope.
Long live Pope Cardinal 52!
```

## Configuration

The main simulation settings are defined near the beginning of
`PapalConclave.java`:

```java
static final int NUM_CARDINALS = 135;
static final int TWO_THIRDS = 90;
static final int MIN_SLEEP_TIME = 100;
static final int MAX_SLEEP_TIME = 300;
static final int PERSUASION_DIVISOR = 100;
```

These constants can be adjusted to experiment with different simulation
sizes and discussion behaviour.

## Team project and my role

This project was developed collaboratively by a team of three students.
All team members contributed to the design, implementation, testing, and
documentation.

My role focused particularly on team coordination. I helped organise tasks,
align implementation decisions, monitor progress, combine contributions,
and ensure that the final code and documentation were consistent. I also
participated directly in the collaborative development, testing, and review
of the simulation.

## Project structure

```text
papal-conclave-simulation/
├── PapalConclave.java
├── build.sh
├── README.md
└── .gitignore
```

Compiled `.class` files are generated locally and excluded from Git.

## Limitations

- This is a simplified educational simulation.
- Cardinal behaviour is represented using basic randomised attributes.
- Runs are not deterministic because no fixed random seed is used.
- The simulation does not currently impose a maximum number of rounds.
- It does not model the complete historical, religious, or procedural
  complexity of a real papal conclave.

## Possible improvements

- Command-line configuration for the number of cardinals
- Optional deterministic random seed
- Maximum-round protection
- Automated tests for phase transitions and vote counting
- Graphical visualisation of voting rounds
- Export of round statistics to CSV or JSON

## Intended use

This project was created for education and Java concurrency demonstration.
It does not claim to accurately represent the complete rules or practices
of an actual papal conclave.