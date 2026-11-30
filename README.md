# CS193-Final-Project: Homework Planner

A Tkinter desktop app that displays homework sorted by due date and difficulty.

## The Problem

Homework can become unorganized fast, coming from multiple classes at once, each with its own deadline and
amount of effort. A paper list or a notes app does not reorder itself, so it is easy to misprioritize
assignments. The goal of this project is a simple planner that places the most urgent work at the top automatically, allows you to reorder it yourself when necessary, and remembers everything between sessions.

## How It Works

![System diagram](testing_new_name.png)

Everything is in one file, `planner.py`. The Tkinter window handles the form,
the list and the buttons, and it calls separate functions for the rules:

- **Adding:** you enter a name, a due date (`MM-DD-YYYY`) and a difficulty from
  1 to 5. `validate_assignment` rejects a blank name, a date in the wrong
  format or one that does not exist (like `02-30-2026`), and a difficulty that
  is not a whole number from 1 to 5.
- **Automatic order (default):** after every change, `sort_assignments` puts
  earlier due dates first. For assignments on the same date, harder ones are placed first.
- **Manual order:** select a row and click **Move Up** or **Move Down** to
  reorder it yourself. A new assignment is placed by the sorting rule 
  without moving anything else. **Sort by Rules** switches back to 
  the automatic order.
- **Completing and deleting:** **Toggle Complete** marks the selected row
  `✓ Done` and greys it out. Clicking again undoes the action. **Delete** removes it after
  you confirm.
- **Saving:** after every change, `save_data` writes the list and the order
  mode to `assignments.json`. On startup, `load_data` reads it back. 
  If there is no file yet or there is an error, the list starts empty.

## Tech Stack

- **Language:** Python 3.9+
- **Libraries:** all from Python's standard library, so there's nothing to install with `pip`
  - `tkinter` and `tkinter.ttk`: the window, form, list and buttons
  - `json`: reading and writing the data file
  - `datetime`: checking and comparing due dates
  - `os`: file paths
- **External tools:** Git and GitHub, VS Code
- **Data storage:** a local JSON file, `assignments.json`.

## Setup

This app requires Python 3.9 or newer with Tkinter support.
No packages need to be installed with pip.

### 1. Check Python and Tkinter

On macOS or Linux:

```bash
python3 --version
python3 -m tkinter
```

On Windows:

```powershell
py --version
py -m tkinter
```

The Tkinter command should open a small test window. Close it before continuing.

If you get an error mentioning `_tkinter`, your selected Python installation
does not have working Tkinter support:

- **macOS or Windows:** Install Python from [python.org](https://www.python.org/downloads/), including Tcl/Tk support, then reopen your terminal and repeat the check.
- **Ubuntu/Debian:** Install Tkinter using `sudo apt install python3-tk`.
- **Fedora:** Install Tkinter using `sudo dnf install python3-tkinter`.
- **Conda:** If you already use Conda, activate your environment and try
  `python -m tkinter`. If it works, use `python planner.py` to launch the app.

Use the same Python command for both the Tkinter check and running the app.

### 2. Clone the repository

```bash
git clone https://github.com/rdas25/CS193-Final-Project.git
cd CS193-Final-Project
```

### 3. Run the planner

On macOS or Linux:

```bash
python3 planner.py
```

On Windows:

```powershell
py planner.py
```

If you verified Tkinter using Conda's `python`, run:

```bash
python planner.py
```

The planner opens with an empty list on first use. It creates
`assignments.json` automatically when you add an assignment.

### Example: the app running

![Homework Planner running](running_example.png)

### Example input and output

**Input**, added in this order:

| Name       | Due date   | Difficulty |
|------------|------------|------------|
| Physics    | 12-10-2026 | 4          |
| Math       | 12-01-2026 | 2          |
| Science    | 12-10-2026 | 5          |

**Output** (automatic order):

| Status | Assignment | Due date   | Difficulty |
|--------|------------|------------|------------|
| To Do  | Math       | 12-01-2026 | 2          |
| To Do  | Science    | 12-10-2026 | 5          |
| To Do  | Physics    | 12-10-2026 | 4          |

*Math* is first because it is due earliest. *Science* and *Physics* have the same date, so the harder one, *Science*, comes first.

**Manual order:** select *Physics* and click **Move Up** twice. The list becomes
*Physics*, *Math*, *Science*, and stays that way until you click **Sort by Rules**.

**Invalid input:** entering `2026-12-01` for the due date shows:

> Due date must be in MM-DD-YYYY format.

## Roadmap

- [x] Create basic Tkinter planner window
- [x] Add assignment entry and homework list (with input validation)
- [x] Save and load assignments using JSON
- [x] Sort homework by due date and difficulty (MVP complete)
- [x] Add assignment completion and deletion (`assignment-status` branch)
- [ ] Add editing for existing assignments
- [x] Clean up code and verify planner workflows
- [x] Document setup, architecture, and completed roadmap
- [x] Add manual ordering with Move Up, Move Down, and Sort by Rules (`manual-ordering` branch)

## Demo

[Video walkthrough](https://youtu.be/vMbN9PevFAE?si=IHWM3nonrktT3TDD)