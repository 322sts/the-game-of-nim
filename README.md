# Game of Nim

A two-player matchstick game in Python, playable in the terminal against the computer. High school computer science project, made in a team of three.

![Game of Nim](images/NimGame.svg)

## Rules

- The game starts with 20 matches.
- Each player takes 1, 2 or 3 matches in turn.
- Whoever takes the last match loses.

The starting player is drawn at random. For now, the computer plays random legal moves.

## Run it

You only need Python 3.

```sh
git clone https://github.com/322sts/the-game-of-nim.git
cd the-game-of-nim
python nim.py
```

The game is in French.

## Code

| File | Role |
| --- | --- |
| `nim.py` | Main program: runs the game loop |
| `fonctions_jeu.py` | Game logic: choosing, removing matches, changing player |
| `fonctions_affichage.py` | Text display |
| `constantes.py` | Number of matches and player codes |
| `test_unitaires.py` | Tests of the rules, written with assertions |

To run the tests (type `2` when asked):

```sh
python test_unitaires.py
```

## Contact

Alban Grelaud - [LinkedIn](https://www.linkedin.com/in/albangrelaud/)
