# RPG Character Creator

A simple Python function that creates and validates a role-playing game (RPG) character.

The function ensures that a character's name and attributes meet predefined rules before generating a formatted character sheet.

## Features

- Validates character names:
  - Must be a string.
  - Cannot be empty.
  - Cannot exceed 10 characters.
  - Cannot contain spaces.

- Validates character stats:
  - All stats must be integers.
  - Each stat must be between 1 and 4.
  - The total points allocated must equal 7.

- Generates a visual character sheet using:
  - **●** for allocated stat points.
  - **○** for unallocated stat points.

---

## Function Signature

```python
create_character(name, strength, intelligence, charisma)
```

### Parameters

| Parameter | Type | Description |
|------------|------|-------------|
| name | str | Character name |
| strength | int | Strength stat (1–4) |
| intelligence | int | Intelligence stat (1–4) |
| charisma | int | Charisma stat (1–4) |

---

## Validation Rules

### Character Name

| Condition | Return Value |
|------------|-------------|
| Name is not a string | `"The character name should be a string"` |
| Name is empty | `"The character should have a name"` |
| Name is longer than 10 characters | `"The character name is too long"` |
| Name contains spaces | `"The character name should not contain spaces"` |

### Character Stats

| Condition | Return Value |
|------------|-------------|
| Any stat is not an integer | `"All stats should be integers"` |
| Any stat is less than 1 | `"All stats should be no less than 1"` |
| Any stat is greater than 4 | `"All stats should be no more than 4"` |
| Total stat points are not equal to 7 | `"The character should start with 7 points"` |

---

## Example Usage

```python
print(create_character("ren", 4, 2, 1))
```

### Output

```text
ren
STR ●●●●○○○○○○
INT ●●○○○○○○○○
CHA ●○○○○○○○○○
```

---

## Example Validation Errors

### Invalid Name Type

```python
create_character(123, 4, 2, 1)
```

Output:

```text
The character name should be a string
```

### Empty Name

```python
create_character("", 4, 2, 1)
```

Output:

```text
The character should have a name
```

### Stats Not Integers

```python
create_character("ren", 4, 2.5, 1)
```

Output:

```text
All stats should be integers
```

### Incorrect Total Points

```python
create_character("ren", 4, 4, 1)
```

Output:

```text
The character should start with 7 points
```

---

## How the Character Sheet Works

Each stat is displayed using a 10-dot scale:

- **●** = Allocated stat point
- **○** = Remaining available positions

Example:

```text
STR ●●●○○○○○○○
```

represents a Strength value of **3**.

---

## Project Purpose

This project demonstrates:

- Function creation
- Input validation
- Conditional logic
- String formatting
- List operations
- Python's `all()` function
- Nested helper functions

It is a beginner-friendly exercise for learning Python fundamentals while building a small RPG-themed application.