# Sorting Algorithms Analysis

Study and comparison of three sorting algorithms — Cocktail Sort, 
Shell Sort and Radix Sort — analysing their behaviour, complexity 
and performance relative to classical algorithms.

## Overview

This project was developed in the context of an Algorithmics course 
and covers three sorting algorithms not typically covered in standard 
curricula. Each algorithm is described in terms of its operating 
mechanism, advantages, disadvantages and time complexity.

## Algorithms Covered

Cocktail Sort — bidirectional variant of Bubble Sort. Traverses the 
list in both directions, reducing the number of passes needed.  
Complexity: O(n) best case, O(n²) average and worst case.

Shell Sort — improvement over Insertion Sort. Compares elements 
separated by a decreasing gap, progressively sorting the list before 
a final Insertion Sort pass.  
Complexity: O(n log n) best case, O(n²) worst case.

Radix Sort — non-comparative algorithm that sorts elements digit by 
digit, from least to most significant position using bucket distribution.  
Complexity: O(n * d) in all cases, where d is the number of digits.

## Files

- Projeto_Algoritmia.docx — full written report
- Algoritmos_de_Ordenação.pptx — presentation slides

## Tools

Python