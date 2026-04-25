# CS3081-Assignment2

# AI in My City

# Name: Ohoud Alamoudi

# SID: S24109009

----------------------------------------------------

# Description

This is my assignment 2 for CS3081. In this assignment I used BFS for pathfinding and propositional logic for reasoning.

Part 1 focuses on finding the shortest path between cities, while Part 2 uses a knowledge base to solve a logical problem.

----------------------------------------------------

# Implementation approach

In Part 1, I added two cities (Abha and Yanbu) and used BFS to find the shortest path from Makkah to Yanbu.

In Part 2, I completed the knowledge base by adding a missing symbol and clues, then used model checking to answer queries.

----------------------------------------------------

# Challenges and solutions

challenge 1: understanding BFS
solution: traced steps and observed node visits

challenge 2: updating city connections
solution: added cities on both sides

challenge 3: writing logic rules
solution: followed lab examples step by step

----------------------------------------------------

# Exercises

## Exercise 1 (Search)

Start: Makkah
Goal: Yanbu

Path:
Makkah → Madinah → Yanbu

Steps: 2

BFS visited extra cities: Yes (e.g., Jeddah)

----------------------------------------------------

## Exercise 2 (Knowledge)

Lina guilty > YES
Nora suspicious > NO
Sara has key > NO

----------------------------------------------------

## Exercise 3

Lina is guilty because she was seen, which implies she has a key, and that implies she is guilty.

Nora is not suspicious because she has an alibi.

The knowledge base cannot prove a statement unless it is logically derived from facts and rules.

----------------------------------------------------

## Exercise 4 (Reflection)

BFS finds the shortest path between cities.
The knowledge base uses logic to infer facts.

----------------------------------------------------

# Screenshots

### Screenshot 1 (search):

![part1](s.png)

### Screenshot 2 (knowledge):

![part2](k.png)


