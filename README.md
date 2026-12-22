# Acid–Base Titration Simulator

A Java application that simulates strong acid–strong base titrations, calculates pH after each addition, and visualizes the resulting titration curve.

The simulator estimates the equivalence point using numerical differentiation and supports persistent experiment storage and comparison.

![Titration Curve](graph_screenshot.png)

## Features

- Configurable concentrations, volumes, and volume increments
- Stepwise pH calculations based on reaction stoichiometry
- Classification of acidic, neutral, and basic regions
- Floating-point tolerance for improved numerical stability near equivalence
- Numerical estimation of the equivalence point
- Custom curve visualization using Java Swing and Graphics2D
- Persistent experiment storage using SQLite and JSON
- Unique experiment identifiers using UUIDs
- Average pH comparison across individual experiment runs

## Technologies

| Technology | Purpose |
|------------|---------|
| Java | Simulation logic and numerical calculations |
| Swing | Graphical interface |
| Graphics2D | Custom curve rendering |
| SQLite | Experimental data storage |
| JDBC | Database connectivity |
| Gson | JSON serialization and deserialization |

## Project Structure

```text
Titration-Simulator-Java/
├── src/
│   ├── Chemistry.java
│   ├── TitrationSimulator.java
│   ├── TitrationGraph.java
│   ├── SqlManager.java
│   ├── ExperimentData.java
│   └── lib/
│       ├── gson-2.10.1.jar
│       └── sqlite-jdbc.jar
├── graph_screenshot.png
└── README.md
```

| File | Responsibility |
|------|----------------|
| `Chemistry.java` | Application entry point and user input validation |
| `TitrationSimulator.java` | Simulation logic and equivalence point estimation |
| `TitrationGraph.java` | Curve visualization and graphical rendering |
| `SqlManager.java` | Database operations and SQL aggregation |
| `ExperimentData.java` | JSON serialization and data retrieval |

## How to Run

### Prerequisites

- Java Development Kit (JDK) 17 or later
- SQLite JDBC driver
- Gson library

Ensure the required JAR files are located in `src/lib/`.

### Clone the Repository

```bash
git clone https://github.com/Emillyowino/Titration-Simulator-Java.git
cd Titration-Simulator-Java
```

### Windows

```bash
javac -cp "src/lib/*" -d out src/*.java
java -cp "out;src/lib/*" Chemistry
```

### macOS / Linux

```bash
javac -cp "src/lib/*" -d out src/*.java
java -cp "out:src/lib/*" Chemistry
```

## Example Simulation

### Input Parameters

| Parameter | Value |
|-----------|-------|
| Acid concentration | 0.1 mol/L |
| Acid volume | 25 mL |
| Base concentration | 0.1 mol/L |
| Maximum base volume | 50 mL |
| Volume increment | 0.5 mL |

### Theoretical Results

| Property | Expected Value |
|----------|----------------|
| Initial pH | 1.00 |
| Equivalence volume | 25.00 mL |
| pH at equivalence | 7.00 |
| Final pH | 12.52 |

## How It Works

The simulator calculates the number of moles of acid and base at each volume increment using the relationship:

**n = C × V**

The pH is then determined by the excess reactant.

| Region | Calculation |
|--------|-------------|
| Before equivalence | pH = −log₁₀[H⁺] |
| At equivalence | pH = 7 at 25°C |
| After equivalence | pH = 14 + log₁₀[OH⁻] |

### Equivalence Point Estimation

The simulator uses finite differences to approximate the rate of change of pH with respect to the volume of base added.

**|ΔpH / ΔV|**

The interval with the greatest absolute slope is used to estimate the equivalence point.

A relative floating-point tolerance is applied when comparing acid and base mole quantities to reduce rounding errors near equivalence.

## Data Storage and Comparison

Each simulation generates a unique experiment identifier using Java's UUID class, allowing individual runs to be distinguished across storage formats.

- **SQLite:** Stores experiment identifiers, volume readings, and calculated pH values in `experiments.db`.
- **JSON:** Stores experiment records and their associated data points in `experiments.json` using Gson.
- **Experiment comparison:** Uses SQL aggregation to calculate the average pH of each independently identified run.

## Current Limitations

- Supports strong acid–strong base titrations with 1:1 stoichiometry.
- Assumes a constant temperature of 25°C.
- Equivalence point estimation depends on the selected volume increment and simulation range.
- The simulator may report an equivalence point even when the simulated range does not reach it.
- Calculated pH values are restricted to the range 0–14.

## Future Improvements

- Support for weak acids and bases
- Automated unit testing with JUnit
- Maven dependency management
- Improved graph scaling and axis labeling
- Interactive experiment configuration
- Validation of equivalence point detection against theoretical results

## Author

Emilly Owino
