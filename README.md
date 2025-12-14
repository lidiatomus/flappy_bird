# 🎮 Flappy Bird AI — Music Edition

## Project Overview

This project is an implementation of **Flappy Bird** with both **manual gameplay** and an **autonomous AI mode**

In addition to fulfilling all required specifications from the assignment, the project introduces a **music-themed customization system**, allowing players to choose between multiple singer avatars, each with unique visuals and music.

The goal is to demonstrate:

* clean software architecture
* separation of concerns (UI, logic, AI)
* application of genetic algorithms
* creative UI extensions without altering core mechanics

---

## ✨ Features

* **Title Screen**

  * Game title
  * Copyright
  * Manual Mode
  * Autonomous Mode
  * Highest Score popup (manual & AI)

* **Tutorial Screen**

  * Mode-dependent instructions
  * Start button

* **Manual Mode**

  * Mouse click / SPACE to flap
  * Live score display

* **Autonomous Mode**

  * Birds controlled by a single-layer perceptron
  * Genetic algorithm with:

    * speciation
    * fitness evaluation
    * selection
    * mutation

* **Game Over Screen**

  * Current score
  * Best score
  * Replay button
  * Share button (dummy)

---

### 🎵 Extra Features (Personal Touch)

* **Singer / Avatar Selection**

  * Choose between 3 music-themed characters:

* **Per-Singer Customization**

  * Unique bird/avatar sprite
  * Unique pipe design
  * Unique background
  * Unique background music

* **Dynamic Music System**

  * Music starts when gameplay begins
  * Music changes based on selected singer
  * Music stops on Game Over

* **Improved UI/UX**

  * Back buttons for navigation
  * Clean screen transitions
  * Visual feedback on selection

> All customizations are **purely visual/audio** and do **not** affect gameplay difficulty or AI behavior.

---

## 🧠 AI Description (Autonomous Mode)

Each bird is controlled by a **single-layer perceptron** with the following inputs:

* Distance to the top pipe
* Distance to the next pipe
* Distance to the bottom pipe
* Bias

The perceptron output passes through a **sigmoid activation function** and determines whether the bird should flap.

Birds evolve using a **genetic algorithm**, which includes:

* speciation based on weight similarity
* individual and species fitness
* elitism (champion preservation)
* mutation-based offspring generation


## ⚙️ Technologies Used

* **Python 3**
* **Pygame**
* Object-oriented design
* State-based UI architecture

## 🎮 Controls

### Manual Mode

* **Mouse click** or **SPACE** → flap

### Autonomous Mode

* No input required
* Observe AI evolution

---

## ⚠️ Disclaimer

This project is created **strictly for educational purposes**.

All singer characters are used as **parody / tribute representations** and are **not affiliated** with or endorsed by the real artists.

---


