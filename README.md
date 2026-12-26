# Quiz CLI

## Project Overview

An interactive command-line quiz game for practicing JavaScript, Node.js, and general programming concepts. Choose a category and quiz length, answer multiple-choice questions, and review your score and any incorrect answers.

> **Repository layout note:** The checked-in source files are currently at the repository root, but `index.js` imports modules from `src/` and loads question data from `data/`. As a result, the current checkout is not runnable as-is: `npm start` will fail to resolve those paths. See [Troubleshooting](#troubleshooting) for the expected layout and ways to resolve this mismatch.

## Key Features

- Three built-in question categories: JavaScript Basics, Node.js Fundamentals, and General Programming.
- Choose all questions or a shorter set of 3 or 5 when that length is available.
- Shuffles question order for each quiz.
- Multiple-choice questions with explanations.
- Progress bar and per-question correctness feedback.
- Final score, performance message, and review of incorrect answers.
- Option to play another round.
- Terminal styling using ANSI escape codes, with no color-library dependency.

## Technologies Used

- JavaScript with ECMAScript modules (`"type": "module"`).
- Node.js built-in modules: `node:fs/promises`, `node:url`, `node:path`, `node:readline`.
- JSON for quiz question data.
- Node.js built-in test runner is configured through the npm `test` script.

There are no third-party npm dependencies declared in `package.json`.

## Prerequisites

- Node.js **18.0.0 or newer**.
- npm for the documented npm commands. npm is normally bundled with Node.js.
- A terminal that supports interactive standard input/output. ANSI escape sequences and some Unicode symbols are used for formatting.

## Installation

Clone the repository and change into its directory:

```bash
git clone https://github.com/archanakaruna2023/test-app.git
cd test-app
```

The project declares no external dependencies, so installing packages is not required. You can run `npm install` if desired, but it will not install any application dependencies.

### Required file layout

The application code expects the following paths:

```text
index.js
src/
  colors.js
  input.js
  quiz.js
data/
  questions.json
```

The repository currently lists `colors.js`, `input.js`, `quiz.js`, and `questions.json` at the root rather than in those directories. To run the application without changing its imports, arrange the files into the expected layout:

```bash
mkdir -p src data
mv colors.js input.js quiz.js src/
mv questions.json data/
```

Alternatively, change the imports in `index.js` and the path assembled by `loadQuestions()` to match the root-level layout. Keep the quiz logic imports consistent with the chosen layout.

## Usage

After the file paths are aligned with the expectations above, start the interactive quiz with either command:

```bash
npm start
```

or:

```bash
node index.js
```

Choose a category and quiz length by entering the displayed option number. The program then asks each question, provides feedback and an explanation where available, and displays your results. Enter `y` when asked to play again, or another response to finish.

### Example session (illustrative)

Exact question order is randomized, and the wording of prompts is produced by the application. A session follows this general flow:

```text
Choose a category:
  1. JavaScript Basics
  2. Node.js Fundamentals
  3. General Programming

Your choice (enter number): 1

How many questions?
  1. All questions
  2. 3 questions
  3. 5 questions

Your choice (enter number): 2

Question 1 of 3
What keyword is used to declare a constant in JavaScript?
  1. var
  2. let
  3. const
  4. define

Your choice (enter number): 3
✓ Correct!
```

The exact question order is random; questions and options come from `questions.json` (expected at `data/questions.json` by the current entry point). Answer choices are selected by their displayed number, starting at 1.

## Project structure

The repository files currently appear in this layout:

```text
test-app/
├── .DS_Store
├── README.md
├── colors.js
├── index.js
├── input.js
├── package.json
├── questions.json
├── quiz.js
└── test-app.zip
```

`.DS_Store` and `test-app.zip` are present in the repository, but are not read by the application code described here. The expected `src/` and `data/` directories are not present in the current listing; this is the path mismatch described above.

## Detailed File Descriptions

- **`package.json`** — Declares the package as `quiz-cli` version `1.0.0`, enables ES modules, specifies Node.js `>=18.0.0`, and provides `start` and `test` scripts. It declares the project license as MIT and lists no dependencies.
- **`index.js`** — Application entry point. Loads the question JSON, displays the welcome banner, prompts for category and quiz size, runs the quiz loop, offers replay, and handles top-level errors. It currently expects the other modules under `src/` and question data under `data/`.
- **`quiz.js`** — Defines the `Quiz` class. It shuffles questions, tracks progress and answers, renders questions and feedback, and prints the final score and incorrect-answer review.
- **`input.js`** — Wraps Node's built-in `readline` interface with prompt, selection, confirmation, and Enter-to-continue helpers. Invalid numeric selections are requested again.
- **`colors.js`** — Provides ANSI terminal styling helpers for success, error, warning, information, and other text styles; it does not use a third-party package.
- **`questions.json`** — Defines the quiz categories and question data. Each question has a prompt, an array of options, a zero-based correct-answer index, and an optional explanation.
- **`test-app.zip`** — An archive stored in the repository; the application does not refer to it.
- **`.DS_Store`** — A macOS Finder metadata file; the application does not refer to it.

## Application behavior

1. `index.js` loads `categories` from the JSON data file and displays the category names.
2. The player chooses a category and then the available quiz length. The length menu always offers all questions and offers 3 or 5 only if the category has enough questions.
3. A `Quiz` instance copies and shuffles the selected question set using Fisher–Yates.
4. For every question, the player selects an answer by number. The app records the answer, reports whether it was correct, and displays the explanation when provided.
5. At the end, the app displays the score and a performance message, then lists incorrect answers with the player's answer and the correct answer.
6. The player can choose whether to start another round.

In the supplied question data, all three categories contain five questions. The `answer` field is a zero-based index into `options`, while the interactive menu numbers choices starting at 1.

## Configuration

There are no environment variables or external configuration files. Quiz content is configured in `questions.json`:

- `categories` is an object keyed by category identifier.
- Each category has a display `name` and a `questions` array.
- Each question has a `question` string, an `options` array, an integer `answer` index, and optionally an `explanation` string.

When adding questions, ensure `answer` points to an existing option using zero-based indexing. If a category contains fewer than 3 or 5 questions, the corresponding shortened quiz option is hidden automatically. The entry point currently reads this file from `data/questions.json`.

## Testing Instructions

Run the configured test command with:

```bash
npm test
```

This invokes `node --test`. No test files are present in the repository listing, so the package currently provides the test-runner command but no project-specific automated tests. Add tests using Node's built-in test conventions (for example, files named `*.test.js`) to exercise quiz logic and input behavior.

## Error handling

- Invalid menu numbers are rejected and the input prompt repeats.
- Errors while loading/parsing question data or running the main loop are caught in `index.js`, printed with a stack trace, and cause the process to exit with status `1`.
- The top-level `finally` block closes the readline interface.
- The current source/data path mismatch causes a module-resolution error before normal quiz play; see [Troubleshooting](#troubleshooting).

## Troubleshooting

### `ERR_MODULE_NOT_FOUND` for `./src/input.js`, `./src/quiz.js`, or `./src/colors.js`

The repository currently stores these files at the root, while `index.js` imports them from `src/`. Create the expected directory and move the files, or update the import paths in `index.js` to use the root-level files.

### Question file cannot be found

`loadQuestions()` looks for `data/questions.json` relative to `index.js`, but the repository currently lists `questions.json` at the root. Move it to `data/questions.json` or update the path in `loadQuestions()` to match its actual location.

### Input appears stuck or menu selection is rejected

The application is interactive: type the number shown next to an option and press Enter. Selection numbers must be between `1` and the number of available options. At the pause prompts, press Enter to continue.

### Terminal formatting looks unusual

The color helpers emit ANSI escape codes and the interface includes Unicode characters. Use a terminal with ANSI and Unicode support if those render incorrectly.

### `npm test` does not run project tests

The `test` script runs Node's test runner, but no test files are currently listed. Add test files before expecting project-specific test coverage.

## Contribution Guidelines

Contributions are welcome. A practical workflow is:

1. Fork the repository and create a branch for your change.
2. Keep the source layout consistent with the imports and data path in `index.js`, or update those paths together.
3. For question-data changes, preserve the documented JSON structure and zero-based answer indices.
4. Add or update tests for behavior changes using the built-in Node.js test runner.
5. Run `npm test` and verify the interactive application manually after resolving the current file-layout mismatch.
6. Open a pull request describing the change and any verification performed.

## License Information

`package.json` declares the project as licensed under the **MIT License**. A separate `LICENSE` file was not present in the repository listing, so consult the repository owner or add the MIT license text before relying on or redistributing the project under that license.