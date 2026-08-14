# Advance-Calculator
# Advance Calculator

A simple yet powerful command-line calculator built in Python. It supports both basic arithmetic and advanced mathematical operations through an easy-to-use menu interface.

## Features

- Addition, Subtraction, Multiplication, Division
- Power (exponentiation)
- Square Root
- Factorial
- Logarithm (custom base)
- Trigonometric functions: Sine, Cosine, Tangent (degrees)
- Input validation and error handling (e.g., divide by zero, negative square roots)

## Requirements

- Python 3.6 or higher (no external libraries needed — uses only the built-in `math` module)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Advance-Calculator.git
   cd Advance-Calculator
   ```

2. Run the calculator:
   ```bash
   python calculator.py
   ```

## Usage

When you run the script, you'll see a menu like this:

```
========== ADVANCE CALCULATOR ==========
1.  Addition            (a + b)
2.  Subtraction         (a - b)
3.  Multiplication      (a * b)
4.  Division             (a / b)
5.  Power                (a ^ b)
6.  Square Root          (√a)
7.  Factorial            (a!)
8.  Logarithm            (log base b of a)
9.  Sine                 (in degrees)
10. Cosine               (in degrees)
11. Tangent              (in degrees)
0.  Exit
=========================================
```

Simply enter the number corresponding to the operation you want, then follow the prompts to enter your values.

## Project Structure

```
Advance-Calculator/
├── calculator.py   # Main calculator script
└── README.md       # Project documentation
```

## Contributing

Contributions are welcome! Feel free to fork this repository, make changes, and submit a pull request.

## License

This project is open-source and available under the [MIT License](LICENSE).
