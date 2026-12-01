# C Projects

A collection of small programs written in C. Each project sits in its own folder, so you can read the code, compile it and run it on its own.

I built these to practise core C skills: control flow, functions, user input, and organising code so it stays readable.

## Projects

| Project | What it does | Folder |
| --- | --- | --- |
| Number Guessing Game | The program picks a secret number and you guess it with the help of hints. | [`Number_Guessing_Game`](./Number_Guessing_Game) |
| Simple Calculator | Performs basic arithmetic on the numbers you enter. The C logic lives in the backend folder. | [`Simple_Calculator/backend`](./Simple_Calculator/backend) |

More projects will be added over time.

## Project showcase page

The repository includes an `index.html` page that lists every project with a short description and a link to its source. To view it online, turn on GitHub Pages:

1. Open **Settings** → **Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then click **Save**.

Your page will be available at `https://codecraftedbykk.github.io/C-Project/`.

## Getting started

### What you need

- A C compiler such as [GCC](https://gcc.gnu.org/) or Clang
- Git

Check that the compiler is installed:

```bash
gcc --version
```

### Clone the repository

```bash
git clone https://github.com/CodeCraftedByKK/C-Project.git
cd C-Project
```

### Compile and run a project

Open a project folder, compile its `.c` file and run the result. Replace `main.c` with the real file name:

```bash
cd Number_Guessing_Game
gcc main.c -o game
./game
```

On Windows, run `game.exe` instead of `./game`.

For clearer warnings while you learn, add the `-Wall -Wextra` flags:

```bash
gcc -Wall -Wextra main.c -o game
```

## Repository structure

```text
C-Project/
├── Number_Guessing_Game/
├── Simple_Calculator/
│   └── backend/
├── index.html
└── README.md
```

## Adding a new project

1. Create a new folder with a clear name, for example `Tic_Tac_Toe`.
2. Add your `.c` source files to it.
3. Add a row to the **Projects** table in this README.
4. Add an entry to the `projects` list in `index.html`.

## Concepts practised

- Variables, data types and operators
- Conditions and loops
- Functions and modular code
- Reading and validating user input
- Random number generation with `rand()` and `srand()`

## Author

Made by [CodeCraftedByKK](https://github.com/CodeCraftedByKK).

If you have a suggestion or find a bug, feel free to open an [issue](https://github.com/CodeCraftedByKK/C-Project/issues).
