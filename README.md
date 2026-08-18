# Mad Libs Generator

A simple **Mad Libs Generator** built with Python.

The program reads a story from a text file, finds the words written inside `< >`, asks the user to enter their own words, and replaces the placeholders with the user's answers.

## Features

* Reads the story from a `.txt` file
* Automatically finds placeholders inside `< >`
* Asks the user for each required word
* Replaces all placeholders with the user's answers
* Displays the completed story in the terminal

## Project Structure

```text
Mad-Libs/
│
├── main.py
├── story.txt
└── README.md
```

## Requirements

* Python 3.x
* No external libraries are required.

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/shweshd/Madlibs-Generator.git
```

### 2. Navigate to the project folder

```bash
cd Madlibs-Generator
```

### 3. Make sure the files are in the same folder

```text
Mad-Libs/
├── main.py
├── story.txt
└── README.md
```

### 4. Run the program

```bash
python main.py
```

### 5. Enter the requested words

The program will ask you to enter words for placeholders such as:

```text
<name>
<place>
<person>
<animal>
<thing>
<action>
<feeling>
```

Enter a word for each placeholder.

### 6. View the completed story

After all the words have been entered, the program replaces the placeholders with your answers and displays the completed story in the terminal.

## Example

### Story

```text
One day, <name> went to the <place> with <person>.

They saw a <animal> carrying a <thing>.
```

### Input

```text
Enter a word for <name>: Shwesh
Enter a word for <place>: park
Enter a word for <person>: Rahul
Enter a word for <animal>: dog
Enter a word for <thing>: ball
```

### Output

```text
One day, Shwesh went to the park with Rahul.

They saw a dog carrying a ball.
```

## Concepts Used

This project helped practice:

* `open()` for reading files
* `for` loops
* `enumerate()`
* Sets
* Dictionaries
* String slicing
* `input()`
* String replacement with `replace()`
* Basic Python logic

## Learning Outcome

This project demonstrates how Python can be used to read a file, find specific patterns in text, collect user input, and modify the text dynamically.

## Author

**Shwesh Dubey**
