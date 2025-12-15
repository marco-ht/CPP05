# CPP Module 05

This repository contains my implementation of **C++ Module 05**, developed as part of the 42 School curriculum. This module explores exception handling and repetition in C++, creating a bureaucratic nightmare simulation with bureaucrats, forms, and interns navigating through a complex system of grades and permissions.

**"Repetition and Exceptions"**

## Table of Contents

- [Overview](#overview)
- [General Rules](#general-rules)
- [Exercises](#exercises)
  - [Exercise 00: Mommy, when I grow up, I want to be a bureaucrat!](#exercise-00-mommy-when-i-grow-up-i-want-to-be-a-bureaucrat)
  - [Exercise 01: Form up, maggots!](#exercise-01-form-up-maggots)
  - [Exercise 02: No, you need form 28B, not 28C...](#exercise-02-no-you-need-form-28b-not-28c)
  - [Exercise 03: At least this beats coffee-making](#exercise-03-at-least-this-beats-coffee-making)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Submission and Peer Evaluation](#submission-and-peer-evaluation)
- [Acknowledgments](#acknowledgments)
- [Disclaimer](#disclaimer)
- [License](#license)

## Overview

C++ is a general-purpose programming language created by **Bjarne Stroustrup** as an extension of the C programming language, or "C with Classes". This module introduces the crucial concept of **exception handling** in C++, allowing programs to gracefully handle error conditions without crashing.

Key topics covered in this module:
- **Exception handling** - using try/catch blocks to handle errors
- **Custom exceptions** - creating exception classes for specific error conditions
- **Exception throwing** - signaling errors with `throw`
- **Exception propagation** - how exceptions travel up the call stack
- **Abstract classes** - using pure virtual functions to define interfaces
- **Class hierarchies** - building systems with base and derived classes
- **Design patterns** - implementing factory-like patterns

All exercises must be written in **C++98** and compiled using the appropriate flags.

**Important note:** Exception classes do not need to follow the Orthodox Canonical Form, but all other classes must.

## General Rules

- **Compilation:**
  - Compile with `c++ -Wall -Wextra -Werror`
  - Code must still compile with `-std=c++98`

- **Formatting & Naming:**
  - Exercises are stored in directories `ex00`, `ex01`, `ex02`, …  
  - Class names in `UpperCamelCase` (e.g., `Bureaucrat`, `AForm`)  
  - Source files: `ClassName.cpp`  
  - Header files: `ClassName.hpp` or `ClassName.h`  

- **Allowed / Forbidden:**
  - Allowed: most of the C++ standard library
  - Forbidden: external libraries, C++11 or newer, Boost libraries
  - Forbidden functions: `*printf()`, `*alloc()`, `free()`
  - Forbidden keywords: `using namespace <ns_name>`, `friend` (unless explicitly stated)
  - STL containers and algorithms are only allowed starting from Module 08

- **Design Requirements:**
  - All classes (except exceptions) must follow the Orthodox Canonical Form
  - Avoid memory leaks when using `new` / `delete`
  - Each header must be self-contained and protected by include guards
  - No function implementations inside headers (except templates)

## Exercises

### Exercise 00: Mommy, when I grow up, I want to be a bureaucrat!

**Directory:** `ex00/`  
**Files to turn in:** `Makefile`, `main.cpp`, `Bureaucrat.{h,hpp}`, `Bureaucrat.cpp`

Create a `Bureaucrat` class representing the smallest cog in a vast bureaucratic machine.

**Attributes:**
- `name` (constant) - the bureaucrat's name
- `grade` - ranges from 1 (highest) to 150 (lowest)

**Member functions:**
- `getName()` - returns the bureaucrat's name
- `getGrade()` - returns the bureaucrat's grade
- `incrementGrade()` - increases grade (decreases number)
- `decrementGrade()` - decreases grade (increases number)

**Exceptions:**
- `Bureaucrat::GradeTooHighException` - thrown when grade < 1
- `Bureaucrat::GradeTooLowException` - thrown when grade > 150

**Exception handling:**
```cpp
try {
    Bureaucrat bob("Bob", 0);  // Grade too high
} catch (std::exception & e) {
    std::cout << e.what() << std::endl;
}
```

**Operator overload:**
Must implement insertion operator to print: `<name>, bureaucrat grade <grade>.`

**Key Learning:** Custom exception classes, exception throwing, try/catch blocks.

### Exercise 01: Form up, maggots!

**Directory:** `ex01/`  
**Files to turn in:** Files from previous exercise + `Form.{h,hpp}`, `Form.cpp`

Create a `Form` class that bureaucrats can sign.

**Attributes (all private):**
- `name` (constant) - the form's name
- `signed` (boolean) - whether the form is signed (initially false)
- `gradeToSign` (constant) - grade required to sign (1-150)
- `gradeToExecute` (constant) - grade required to execute (1-150)

**Member functions:**
- Getters for all attributes
- `beSigned(Bureaucrat const & b)` - signs the form if bureaucrat's grade is sufficient

**Exceptions:**
- `Form::GradeTooHighException` - form grade < 1
- `Form::GradeTooLowException` - form grade > 150 or bureaucrat grade too low to sign

**Add to Bureaucrat:**
- `signForm(Form & f)` - attempts to sign the form and prints appropriate message:
  - Success: `<bureaucrat> signed <form>`
  - Failure: `<bureaucrat> couldn't sign <form> because <reason>`

**Key Learning:** Class interaction, const correctness, meaningful error messages.

### Exercise 02: No, you need form 28B, not 28C...

**Directory:** `ex02/`  
**Files to turn in:** `Makefile`, `main.cpp`, `Bureaucrat.[{h,hpp},cpp]`, `AForm.[{h,hpp},cpp]`, `ShrubberyCreationForm.[{h,hpp},cpp]`, `RobotomyRequestForm.[{h,hpp},cpp]`, `PresidentialPardonForm.[{h,hpp},cpp]`

Make the base `Form` class abstract (rename to `AForm`) and create concrete form types.

**Base class changes:**
- Rename `Form` to `AForm` (abstract form)
- Add pure virtual function: `execute(Bureaucrat const & executor) const`

**Concrete forms:**

1. **ShrubberyCreationForm**
   - Required grades: sign 145, exec 137
   - Creates file `<target>_shrubbery` with ASCII trees

2. **RobotomyRequestForm**
   - Required grades: sign 72, exec 45
   - Makes drilling noises, 50% success rate for robotomizing `<target>`

3. **PresidentialPardonForm**
   - Required grades: sign 25, exec 5
   - Informs that `<target>` has been pardoned by Zaphod Beeblebrox

**Execution requirements:**
- Check that form is signed
- Check that executor's grade is sufficient
- Throw exception if requirements not met

**Add to Bureaucrat:**
- `executeForm(AForm const & form)` - attempts to execute form and prints:
  - Success: `<bureaucrat> executed <form>`
  - Failure: explicit error message

**Key Learning:** Abstract classes, polymorphism, file I/O, elegant requirement checking.

### Exercise 03: At least this beats coffee-making

**Directory:** `ex03/`  
**Files to turn in:** Files from previous exercises + `Intern.{h,hpp}`, `Intern.cpp`

Create an `Intern` class that can create forms.

**Intern class:**
- No name, grade, or unique characteristics
- Single member function: `makeForm(std::string formName, std::string target)`

**makeForm() function:**
- Takes form name and target as parameters
- Returns pointer to appropriate `AForm` object
- Prints: `Intern creates <form>`
- If form name doesn't exist, prints explicit error message

**Supported form names:**
- "shrubbery creation"
- "robotomy request"  
- "presidential pardon"

**Important:** Avoid excessive if/else chains. Use a more elegant solution (consider function pointers or similar techniques).

**Example usage:**
```cpp
Intern someRandomIntern;
AForm* rrf;
rrf = someRandomIntern.makeForm("robotomy request", "Bender");
```

**Key Learning:** Factory pattern, function pointers, elegant design alternatives to if/else chains.

## Project Structure

```
CPP05/
├── ex00/
│   ├── Makefile
│   ├── main.cpp
│   ├── Bureaucrat.hpp
│   └── Bureaucrat.cpp
├── ex01/
│   ├── Makefile
│   ├── main.cpp
│   ├── Bureaucrat.hpp
│   ├── Bureaucrat.cpp
│   ├── Form.hpp
│   └── Form.cpp
├── ex02/
│   ├── Makefile
│   ├── main.cpp
│   ├── Bureaucrat.hpp
│   ├── Bureaucrat.cpp
│   ├── AForm.hpp
│   ├── AForm.cpp
│   ├── ShrubberyCreationForm.hpp
│   ├── ShrubberyCreationForm.cpp
│   ├── RobotomyRequestForm.hpp
│   ├── RobotomyRequestForm.cpp
│   ├── PresidentialPardonForm.hpp
│   └── PresidentialPardonForm.cpp
├── ex03/
│   ├── Makefile
│   ├── main.cpp
│   ├── Bureaucrat.hpp
│   ├── Bureaucrat.cpp
│   ├── AForm.hpp
│   ├── AForm.cpp
│   ├── ShrubberyCreationForm.hpp
│   ├── ShrubberyCreationForm.cpp
│   ├── RobotomyRequestForm.hpp
│   ├── RobotomyRequestForm.cpp
│   ├── PresidentialPardonForm.hpp
│   ├── PresidentialPardonForm.cpp
│   ├── Intern.hpp
│   └── Intern.cpp
└── README.md
```

## Installation

1. **Clone the Repository:**

   ```sh
   git clone https://github.com/marco-ht/CPP05.git
   cd CPP05
   ```

2. **Build the Desired Exercise:**

   ```sh
   cd ex00 && make
   ```

## Usage

Each exercise produces its own executable. Navigate to the exercise directory and run:

**Exercise 00:**
```sh
./bureaucrat
```

**Exercise 01:**
```sh
./form
```

**Exercise 02:**
```sh
./forms
```

**Exercise 03:**
```sh
./intern
```

Each program demonstrates exception handling, form signing, execution, and the factory pattern for creating forms.

## Submission and Peer Evaluation

- Submit your project through the designated Git repository.
- Only the files within your Git repository will be evaluated during defense.
- Double-check that all file names and structures match the subject requirements.
- Ensure your Makefile compiles without relinking and includes all required rules.
- Test extensively with various edge cases and invalid inputs to ensure proper exception handling.

## Acknowledgments

- Thanks to the 42 community, mentors, and fellow students for their guidance and support.
- Special thanks to resources on C++ exception handling and design patterns.

## Disclaimer

**IMPORTANT**:
This project was developed solely as part of the educational curriculum at 42 School. The code in this repository is published only for demonstration purposes to showcase my programming and C++ development skills.

**Academic Integrity Notice**:
It is strictly prohibited to copy or present this code as your own work in any academic submissions at 42 School. Any misuse or uncredited use of this project will be considered a violation of 42 School's academic policies.

## License

This repository is licensed under the Creative Commons - NonCommercial-NoDerivatives (CC BY-NC-ND 4.0) license. You are free to share this repository as long as you:

- Provide appropriate credit.
- Do not use it for commercial purposes.
- Do not modify, transform, or build upon the material.

For further details, please refer to the CC BY-NC-ND 4.0 license documentation.

Developed with dedication and in strict adherence to the high standards of 42 School.
