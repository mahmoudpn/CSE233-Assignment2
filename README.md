# OS Lab 5 - Assignment 2

This project contains the C programs, Makefile, screenshots, and answers for Lab 5 (Process Management, Linker, and Loader).

## Project Files

- `process_creation.c`: Creates a child process using `fork()`.
- `file1.c` and `file2.c`: Demonstrates linking two C files together.
- `simple_program.c`: Used to check dynamic libraries with `ldd`.
- `Makefile`: Compiles all C programs into executables.
- `answers.txt`: Contains the definitions of Linker and Loader and explains each file.
- `screenshots/`: Contains screenshots of compiling and running each program.

## Usage

To compile all programs:
```bash
make
```

To run the programs:
```bash
./process_creation
./output_program
./simple_program
ldd simple_program
```

To remove executable files:
```bash
make clean
```

## License

[MIT](https://choosealicense.com/licenses/mit/)
