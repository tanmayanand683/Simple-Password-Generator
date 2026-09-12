# 🔐 Simple Password Generator

A simple **Password Generator GUI application** built using **Python and Tkinter**.

This project allows users to generate random passwords by selecting a desired password length and optionally including special characters.

## ✨ Features

* 🔢 Choose the password length
* 🔐 Generate random passwords
* 🔤 Uses uppercase and lowercase letters
* 🔢 Includes numbers
* 🔣 Optional special characters
* 📋 Copy the generated password to the clipboard
* 🔄 Reset the application
* 🖥️ Simple graphical user interface

## 🛠️ Technologies Used

* **Python 3**
* **Tkinter** – GUI development
* **Random** – Random password generation
* **String** – Character sets for password generation

## 📂 Project Structure

```text
Simple-Password-Generator/
│
├── Password_Generator.py
├── icon.png
├── reset.png
└── README.md
```

### File Description

| File                    | Description             |
| ----------------------- | ----------------------- |
| `Password_Generator.py` | Main Python application |
| `icon.png`              | Application window icon |
| `reset.png`             | Reset button icon       |
| `README.md`             | Project documentation   |

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/tanmayanand683/Simple-Password-Generator.git
```

### 2. Open the project folder

```bash
cd Simple-Password-Generator
```

### 3. Run the program

```bash
python Password_Generator.py
```

No external Python packages are required because Tkinter, `random`, and `string` are included with standard Python installations.

## 🎯 How to Use

1. Enter the desired password length.
2. Click **OK**.
3. Select **Special Characters required?** if you want special characters.
4. Click **Generate**.
5. Your generated password will appear.
6. Click **Copy** to copy the password to your clipboard.
7. Click the **Reset** button to start again.

## 🔤 Characters Used

### Without special characters

The generator uses:

```text
A-Z
a-z
0-9
```

### With special characters

The generator uses:

```text
A-Z
a-z
0-9
! @ # $ % &
```

## ⚙️ How the Password Is Generated

The program uses Python's `random.choice()` to randomly select characters from the available character set.

The available characters depend on whether the **Special Characters** option is enabled.

For example:

```text
Without special characters:
aZ7kP2mQ

With special characters:
aZ7#kP2@m
```

## ⚠️ Security Note

This project is primarily a **learning project** for practicing Python, Tkinter, input validation, randomization, and clipboard functionality.

The current version uses Python's `random` module. For passwords intended for serious security purposes, Python's `secrets` module would be more appropriate because it is designed for security-sensitive random generation.

## 🔮 Future Improvements

Possible improvements for future versions:

* Password strength indicator
* Custom special-character selection
* Show/hide password option
* Password generation history
* Copy confirmation message
* Improved GUI design
* Minimum and maximum password-length limits
* Use Python's `secrets` module for security-focused generation

## 👨‍💻 Author

**Tanmay Anand**

## ⭐ Support

If you found this project useful or interesting, consider giving the repository a ⭐.
