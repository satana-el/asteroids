# Asteroids

A Python implementation of the classic Asteroids arcade game using Pygame.

The game features a player-controlled spaceship, randomly generated asteroids and projectile-based combat.

## Features

- Player-controlled spaceship.
- Asteroid field with asteroid spawning.
- Projectile firing and collision detection.
- Asteroid splitting when hit by projectiles.
- Game-over handling when the player collides with an asteroid.
- Sprite groups for managing game objects and updates.
- Frame-rate-controlled game loop.

## Tech Stack

- Python 3.13+
- Pygame 2.6.1

## Setup

Clone the repository:

```bash
git clone https://github.com/satana-el/asteroids.git
cd asteroids
```

Install dependencies using [uv](https://docs.astral.sh/uv/):

```bash
uv sync
```

## Running the Game

```bash
uv run python main.py
```

## Project Structure

- `main.py` – Game initialization and main game loop.
- `player.py` – Player spaceship logic.
- `asteroid.py` – Asteroid behaviour and splitting.
- `asteroidfield.py` – Asteroid spawning and management.
- `shot.py` – Projectile behaviour.
- `constants.py` – Game configuration and screen dimensions.
- `logger.py` – Game event and state logging.

## Learning Outcomes

This project explores object-oriented programming, game loops, event handling, collision detection, sprite management and basic game development with Pygame.
