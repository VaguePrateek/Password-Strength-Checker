# Password Strength Checker

A simple Python command-line tool that checks the strength of a password based on common security rules. The script asks the user to enter a password, evaluates it against several criteria, and gives feedback on how to improve it.

## Overview

This project is a beginner-friendly cybersecurity utility focused on password hygiene. It helps users understand whether a password is weak, medium, or strong by checking for length, lowercase letters, uppercase letters, numbers, and special characters.

## Features

- Accepts password input from the command line.
- Calculates the password length.
- Checks for:
  - Minimum length of 8 characters
  - Lowercase letters
  - Uppercase letters
  - Numbers
  - Special characters
- Classifies password strength as:
  - Weak
  - Medium
  - Strong
- Provides improvement suggestions when the password is missing recommended elements.

## Project Structure

```text
Cybersec/
|-- passstrength.py
|-- README.md
```

## Requirements

- Python 3.x

No external packages are required. The script only uses Python's built-in `re` module.

## How To Run

1. Open a terminal in the project folder.
2. Run the script:

```bash
python passstrength.py
```

On some systems, you may need to use:

```bash
python3 passstrength.py
```

3. Enter a password when prompted.

## Example

```text
Enter Your Password : Password123
Length of the Password : 11
Strength : Medium
Improve it by adding: a special character
```

Another example:

```text
Enter Your Password : Password@123
Length of the Password : 12
Strength : Strong
Great password!
```

## How Strength Is Calculated

The script gives one point for each condition the password satisfies:

| Condition | Point |
| --- | --- |
| At least 8 characters long | 1 |
| Contains a lowercase letter | 1 |
| Contains an uppercase letter | 1 |
| Contains a number | 1 |
| Contains a special character | 1 |

The final strength is decided from the total score:

| Score | Strength |
| --- | --- |
| 0 to 2 | Weak |
| 3 to 4 | Medium |
| 5 | Strong |

## Code Summary

The main logic is in `passstrength.py`:

- `input()` collects the password from the user.
- `len()` calculates password length.
- Regular expressions from the `re` module check character types.
- A score is built from the checks.
- Missing requirements are stored in a feedback list.
- The result and improvement suggestions are printed to the terminal.

## Future Improvements

- Hide password input while typing using Python's `getpass` module.
- Add checks for common passwords such as `password123` or `admin123`.
- Detect repeated or predictable patterns like `aaaaaa` or `12345678`.
- Wrap the logic in functions to make the script easier to test and reuse.
- Add unit tests for different password examples.

## Security Note

This tool is intended for learning and basic password guidance. It does not store passwords, but password input is currently visible while typing. Avoid testing real sensitive passwords in shared or public terminals.
