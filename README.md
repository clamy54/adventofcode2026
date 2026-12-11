![Advent of Code 2026 in GoLogo](.github/banner.png)

# Advent of Code 2026

[![Language](https://img.shields.io/badge/Language-GoLogo-blue)](https://gologo.be-root.com/)
[![Advent of Code](https://img.shields.io/badge/Advent%20of%20Code-2026-green)](https://adventofcode.com/2026)

Solutions for Advent of Code 2026 written in GoLogo.

*Because a turtle can help the Elves too :)*

## Advent of Code

[Advent of Code](https://adventofcode.com/) is an advent calendar of programming puzzles created by Eric Wastl. Every day in December, a new puzzle unlocks, told as a story about the Elves preparing Christmas. Each puzzle has two parts and every player gets their own input. 

## Language

[GoLogo](https://gologo.be-root.com/) is a modern bilingual Logo interpreter (French / English).

- [Documentation](https://gologo.be-root.com/en/index.html): GoLogo documentation home
- [Getting started](https://gologo.be-root.com/en/getting-started.html): first steps with GoLogo
- [The Logo language](https://gologo.be-root.com/en/language.html): low floor, high ceiling, wide walls
- [Command index](https://gologo.be-root.com/en/index-commands.html): all commands

## Structure

Each day has its own folder:

```
dayN/
├── PART1.GLG      solution for part 1 (French primitives)
├── PART2.GLG      solution for part 2 (French primitives)
├── PART1-EN.GLG   solution for part 1 (English primitives)
├── PART2-EN.GLG   solution for part 2 (English primitives)
└── INPUT.TXT      puzzle input
```

## Running

Requires GoLogo 3.6 or later. Data files are read from the program's folder.

- **VS Code**: install the GoLogo extension, open a `PART1.GLG` and press **F5**.
- **Command line**: `gologo -file day1/PART1.GLG`
