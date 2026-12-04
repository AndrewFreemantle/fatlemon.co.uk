---
title: 'AoC# 2026 - Day 3: Foggy Forest'
permalink: /2026/12/advent-of-code-2026-day03/
excerpt: 'Advent of Code 2026 in C# - Day 3 ⭐️'
redirect_from:
  - /aoc-2026-day03/
tags:
  - Advent of Code
  - 2026
  - Day 3
  - dotnet
---

It's Advent of Code time 🎄

> [Advent of Code](https://adventofcode.com/2026/about) is an [Advent calendar](https://en.wikipedia.org/wiki/Advent_calendar) of small programming puzzles for a variety of skill levels that can be solved in any programming language you like.

### Part 1 ⭐️
Finding squares of trees in a forest: I converted the input into a collection of Trees (a `Point(int x, int y)` - from my [AdventOfCode.Common library](https://www.nuget.org/packages/AndrewFreemantle.AdventOfCode.Common)) then took each tree as potentially the top-left of a square, brute forced a search for the top-right, bottom-right and bottom-left trees using a `for(int i...)` loop.

There are optimisations that could be made if performance was the goal, such as looping through the remaining trees to the right with `y == y && x > top-left.x` but my approach worked in about 1 second.

### Part 2
Finding rotated squares of trees has my cogs turning <i class="fa-solid fa-gear fa-spin"></i> ...
