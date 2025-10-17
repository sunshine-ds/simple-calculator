# Simple Calculator

A beautiful, responsive calculator web application built with Tailwind CSS and vanilla JavaScript. It supports the basic arithmetic operations: addition, subtraction, multiplication, and division. The app is fully responsive, accessible, and stores a short history of calculations in local storage.

Features
- Add, subtract, multiply, divide
- Decimal support
- Clear (AC) and backspace (⌫)
- Equals (=) to compute results
- Keyboard support (numbers, + - * /, Enter, Backspace, Escape)
- Persistent history (saved in localStorage) with clickable entries to reuse results
- Light and dark theme toggle
- Responsive layout for mobile and desktop

Usage
1. Open index.html in any modern web browser.
2. Use the on-screen buttons or your keyboard to enter numbers and operators.
   - Numbers: 0-9
   - Decimal: .
   - Operators: +, -, *, /
   - Enter or = to compute
   - Backspace to delete the last digit
   - Escape to clear (AC)
3. View recent calculations in the History panel. Click a history entry to paste its result into the display.
4. Toggle light/dark mode using the theme button near the top-right.

Accessibility & Behavior
- The calculator uses ARIA attributes and semantic HTML where appropriate.
- Screen readers are informed of display changes via aria-live.
- The UI is keyboard-friendly and supports the common keys mentioned above.

Development
- This is a single-file frontend application (index.html) using the Tailwind CDN (no build step required).
- History is saved under key `simple_calc_history_v1` in localStorage.

License
This project is licensed under the MIT License. See the LICENSE file for details.
