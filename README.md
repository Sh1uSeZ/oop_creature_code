Creature Battle Project (OOP + Git Branching Practice)

This project is designed to help me learn object-oriented programming in Python — especially inheritance — while also practicing important Git concepts such as branching, merging, conflict resolution, and viewing commit history.

The project begins with a base class (Creature) on the main branch. Additional subclasses are created on separate feature branches to simulate a real development workflow.

📘 Learning Objectives
🐍 Python / OOP

Implement custom classes

Use inheritance to create specialized creature types

Override methods such as attack() to change creature behavior

Use constructors and instance attributes effectively

Write simple test code inside main to verify functionality

🌱 Git / Version Control

Initialize a Git repository and set a main branch

Create and switch between branches (git checkout -b)

Merge branches back into main

Resolve merge conflicts manually

View commit history visually with:
git log --graph --all

📁 Project Structure
oop_creature_code/
│
├── creature_simulation.py   # Base Creature class + subclasses:
│                            # FlyingCreature
│                            # SwimmingCreature
│                            # FireCreature
│
└── README.md                # Project documentation


▶️ How to Run and Test the Program

Open the project folder:

cd oop_creature_code


Run the Python program:

python creature_simulation.py


The file will execute built-in test scenarios demonstrating:

Basic creature attacks

Flying creatures attacking from altitude

Swimming creatures diving and attacking underwater

Fire creatures charging fire power and dealing burning damage

Each subclass overrides the attack() method to behave differently.