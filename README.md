My Preprocessor in C

Project Overview

My Preprocessor is a simplified C program that implements basic preprocessing operations on C source files. It reads a C source file, processes preprocessor directives, and generates an expanded source file with the ".i" extension.

The project demonstrates how the C preprocessor works internally.

Objectives

- Remove single-line and multi-line comments.
- Process local header file inclusion.
- Substitute object-like macros.
- Generate an expanded source file with ".i" extension.
- Understand C file handling and string manipulation.

Features

- Comment Removal: Removes "//" and "/* ... */" comments.
- File Inclusion: Processes local header files using "#include "header.h"".
- Macro Substitution: Replaces macros defined using "#define".
- Macro Undefinition: Supports "#undef".
- Output Generation: Automatically generates a ".i" file.
- String Protection: Avoids processing comment markers and macros inside strings and character literals.

Technologies Used

- Programming Language: C
- Compiler: GCC
- Concepts:
  - File handling
  - String manipulation
  - Arrays
  - Structures
  - Pointers
  - Functions
  - Preprocessor directives

Project Structure

my_preprocessor_project/
│
├── my_preprocessor.c
├── input.c
├── header.h
├── README.md
└── input.i

How to Compile

Make sure GCC is installed.

Compile the program using:

gcc my_preprocessor.c -o my_preprocessor

How to Run

Execute the program:

./my_preprocessor input.c

Alternatively, run without arguments:

./my_preprocessor

Then enter the input filename when prompted.

Example Input

input.c

#include <stdio.h>
#include "header.h"

#define NUMBER 10
#define VALUE 20

int main()
{
    // Single-line comment

    /* Multi-line comment */

    int a = NUMBER;
    int b = VALUE;

    printf("a = %d\n", a);
    printf("b = %d\n", b);
    printf("Header value = %d\n", HEADER_VALUE);

    return 0;
}

header.h

#define HEADER_VALUE 50

int add(int a, int b)
{
    return a + b;
}

Expected Output

The program generates:

input.i

The generated file contains the processed C source code:

#include <stdio.h>

int add(int a, int b)
{
    return a + b;
}

int main()
{
    int a = 10;
    int b = 20;

    printf("a = %d\n", a);
    printf("b = %d\n", b);
    printf("Header value = %d\n", 50);

    return 0;
}

Limitations

This project is a simplified preprocessor and does not implement all features of the standard C preprocessor.

- Function-like macros are not supported.
- Conditional directives such as "#ifdef", "#ifndef", "#if", "#else", and "#endif" are not supported.
- Standard system header files are retained as include directives rather than expanded.
- Local header paths are expected relative to the working directory.
- Complex recursive macro expansion is not implemented.

Learning Outcomes

- Understanding the preprocessing stage of C compilation.
- Practical experience with file handling in C.
- Learning string processing and parsing.
- Understanding macro substitution.
- Working with header files.
- Improving problem-solving and debugging skills.

Author

Project Name: My Preprocessor in C
Language: C
Project Type: Mini Project / System Programming
