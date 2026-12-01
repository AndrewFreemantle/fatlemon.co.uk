---
title: 'AoC# 2026 - Day 1: Dusty Shed'
permalink: /2024/12/advent-of-code-2024-day01/
excerpt: 'Advent of Code 2026 in C# - Day 1 ⭐️⭐️'
redirect_from:
  - /aoc-2026-day01/
tags:
  - Advent of Code
  - 2026
  - Day 1
  - dotnet
---

It's Advent of Code time 🎄

> [Advent of Code](https://adventofcode.com/2026/about) is an [Advent calendar](https://en.wikipedia.org/wiki/Advent_calendar) of small programming puzzles for a variety of skill levels that can be solved in any programming language you like.

[The 1st day](https://adventofcode.com/2026/day/1) is usually a gentle warm-up 😉

### Part 1 ⭐️
My approach was to build a [Dictionary<int, int>](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-11.0) to store the Inventory Id and a count of their occurences.

I then combined the ordering, sorting, taking and aggregate functions of [Linq](https://learn.microsoft.com/en-us/dotnet/api/system.linq?view=net-11.0) to arrive at the result.

The only gotcha I could think of here was the multiplication of the 3 dictionary keys resulting in a value greater than [int](https://learn.microsoft.com/en-us/dotnet/api/system.int32?view=net-11.0), but the results were 100&times; smaller than the [max](https://learn.microsoft.com/en-us/dotnet/api/system.int32.maxvalue?view=net-11.0#system-int32-maxvalue) - close, but OK.

### Part 2 ⭐️
This was a simple change to the ordering of Part 1 and after claiming the second star I refactored my solution to remove the duplicate Dictionary population.
