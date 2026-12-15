# Geometry Game

An object-oriented geometry game developed in Python.

## Project description

The application allows users to work with geometric objects,
calculate distances and rectangle areas, and determine whether
a point is located inside a rectangle.

A graphical user interface will be added using Python Turtle.

## Technologies

- Python
- Turtle
- Git
- GitHub
- GitHub Actions
- unittest

## Project setup

Clone the repository:

    git clone https://github.com/matveyklimov8-ux/geometry-game.git

Open the project directory:

    cd geometry-game

Create a virtual environment:

    python3 -m venv .venv

Activate the virtual environment:

    source .venv/bin/activate

Install dependencies:

    python -m pip install -r requirements.txt

## Run the application

    python main.py

## Run the tests

    python -m unittest discover -s tests -v

The additional test `test_area_crossing_both_axes` checks that the area
is calculated from the differences between the corner coordinates
when the rectangle crosses both axes.

## Project status

Under development.

## Author

Matvei Dvoretskii
