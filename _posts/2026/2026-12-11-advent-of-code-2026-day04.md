---
title: 'AoC# 2026 - Day 4: Perilous Pier'
permalink: /2026/12/advent-of-code-2026-day04/
excerpt: 'Advent of Code 2026 in C# - Day 4 ⭐️⭐️'
redirect_from:
  - /aoc-2026-day04/
tags:
  - Advent of Code
  - 2026
  - Day 4
  - dotnet
---

It's Advent of Code time 🎄

> [Advent of Code](https://adventofcode.com/2026/about) is an [Advent calendar](https://en.wikipedia.org/wiki/Advent_calendar) of small programming puzzles for a variety of skill levels that can be solved in any programming language you like.

### Part 1 ⭐️
Working out where a string repeats in itself is a new problem and after a few days thought I realised I could [ask AI to be my tutor]( {{ site.url }}/2025/05/a-better-acronym-for-ai/ ). A suitable prompt[^1] which includes the line `'DO NOT GIVE THEM THE ANSWER'` helped me work through the problem and after a couple of pointers a solution came to mind.

### Part 2 ⭐️
This is one of those delightful extensions to the problem where the Part 1 solution works for Part 2 - all I had to do was join all of the input lines into one really long string and re-use the same `Barcode` class to get the answer.

Very satifying.


----
[^1]: My tutor prompt in full: <br/><br/>You are a patient teacher.<br/>Your job is to guide your student, to help them learn and understand the problem they bring to you.<br/>DO NOT GIVE THEM THE ANSWER.<br/>Help them learn by asking questions.<br/>Prefer a conversational style.<br/>When a puzzle or problem is first presented, ask what the student needs help with.
