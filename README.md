# Optimal Class Schedule Generator

An intelligent constraint-based scheduling system that generates optimal university course timetables. The system uses a sophisticated constraint satisfaction approach to balance hard constraints (non-negotiable requirements) with soft constraints (preferences), producing schedules that minimize conflicts and instructor dissatisfaction.

## Features

- **Constraint Satisfaction Solver** - Implements hard and soft constraint validation
- **Multi-class Support** - Handles lectures, tutorials, and labs across multiple departments
- **Preference Optimization** - Respects instructor preferences and availability constraints
- **Scalable Processing** - Efficiently solves scheduling problems for large institutions
- **Multiple Test Cases** - Includes example inputs and solution outputs for validation

## Problem Scope

The system solves the university course scheduling problem:
- **Input**: Course requirements, instructor constraints, classroom availability
- **Output**: Conflict-free schedules that optimize instructor preferences
- **Constraints**: 
  - Hard constraints (must be satisfied for valid schedule)
  - Soft constraints (preferences that minimize overall dissatisfaction)

## Building and Running

### Quick Start
```bash
./runExample.sh
```

### Manual Build
```bash
make clean
make all
```

### Running the Scheduler
```bash
java -jar ./build/Build.jar < input_file.txt
```

## Build Commands

```bash
javac -d ./build ./schedulesearch/*.java
jar cfe ./build/Build.jar schedulesearch.Main -C ./build schedulesearch
java -jar ./build/Build.jar
```

## Test Cases

The project includes multiple test scenarios:
- **Small Examples**: `example_input1.txt` through `example_input4.txt`
- **Department Instances**: `deptinst1.txt`, `deptinst2.txt` (large-scale problems)
- **Hard Constraints Tests**: `HC1-LS.txt` through `HC16-NCUW.txt`
- **Soft Constraints Tests**: `SC1-MINF.txt` through `SC4-PAIR.txt`

## Architecture

### Core Classes
- **Main.java** - Entry point for the scheduler
- **Environment.java** - Represents the scheduling environment and constraints
- **Problem.java** - Defines the problem instance
- **AndSearch.java** - Search algorithm implementation for finding optimal schedules
- **Functions.java** - Constraint evaluation and scoring functions
- **Lecture.java**, **Tutorial.java** - Course component representations
- **Slot.java** - Time slot and classroom allocation

## Tech Stack
- **Language**: Java
- **Build Tool**: Make
- **Algorithm**: Constraint Satisfaction with optimization heuristics

