### The Problem

Given a file of integers, one per line, arrange the values in order of their frequency
### Part 1

Find the three **most** common values and multiply them together

#### The Algorithm
   
1. Form a frequency table and sort by frequency.
    
2. Extract the three most common values and multiply
    
#### The Code

```
# --- read the data one value per line
⊜⋕ ⊸(¬ ∊ "\n\r") &fras "../data/data01.txt"
# --- classify, group and sort
⍆ ⊕(⊂ ⊃⧻⊢) ⊸⊛
# --- take last three rows & multiply values
/× ⊡₁ ⍉ ↙₋₃
```

### Part 2

Find the three **least** common values and multiply them together
#### The Algorithm
   
1. Form a frequency table and sort by frequency.
    
2. Extract the three least common values and multiply
#### The Code

```
# --- read the data one value per line
⊜⋕ ⊸(¬ ∊ "\n\r") &fras "../data/data01.txt"
# --- classify, group and sort
⍆ ⊕( ⊂ ⊃⧻⊢) ⊸⊛
# --- take first three rows & multiply values
/× ⊡₁ ⍉ ↙₃
```
## Comments

A simple problem for an array language and unusually part 2 is no more difficult than part 1