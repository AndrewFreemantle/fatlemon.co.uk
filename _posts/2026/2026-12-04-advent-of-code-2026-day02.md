---
title: 'AoC# 2026 - Day 2: Fulminating Farmland'
permalink: /2026/12/advent-of-code-2026-day02/
excerpt: 'Advent of Code 2026 in C# - Day 2 ⭐️⭐️'
redirect_from:
  - /aoc-2026-day02/
tags:
  - Advent of Code
  - 2026
  - Day 2
  - dotnet
---

It's Advent of Code time 🎄

> [Advent of Code](https://adventofcode.com/2026/about) is an [Advent calendar](https://en.wikipedia.org/wiki/Advent_calendar) of small programming puzzles for a variety of skill levels that can be solved in any programming language you like.

### Part 1 ⭐️
Straighforward enough, I created a `Move(int currentPosition, char waypoint)` function that returned a `Tuple<int, int>(position, distance)`, and used the new position to jump through the puzzle input, summing the distance.

### Part 2 ⭐️
Rearranging the puzzle input to make furthest distance is a trivial exercise on paper, but I wanted to create a solution that would work for any pattern of waypoints and potentially solve Part 1 as well.

I had the idea for a lookup table: `List<Tuple<char, char, int>>();`
`Item1` is the current waypoint
`Item2` is the next possible waypoint
`Item3` is the distance between them

Finding the next most expensive waypoint from the current one was then a simple [Linq](https://learn.microsoft.com/en-us/dotnet/api/system.linq?view=net-11.0) query, but with the optimisation that it's most expensive to group the same waypoints together once the next different one is found.
It's not quite as simple as multiplying the count of each waypoint by 6 which I nearly did! (the first move to a different waypoint must always be less than 6).

Instead I decided to build a new puzzle input string using the lookup table (excluding waypoints visited) and the count of each waypoint, then fed that back into my Part 1 solution 🙂

I didn't go back an refactor Part 1 to use the lookup table as well because [if it ain't broke](https://www.phrases.org.uk/meanings/if-it-aint-broke-dont-fix-it.html)... 😉
