# Ex.No:06 JavaScript Calculator
## Date:07.12.2026
## NAME: DHARSHA.S
## REFERENCE.NO: 26014588
## AIM
To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM
1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
'''
<!DOCTYPE html>
<html>
<head>
    <title> Calculator</title>

    <style>
        body {
            background: linear-gradient(135deg, #a1c4fd, #c2e9fb);
            font-family: Arial;
            text-align: center;
        }

        h1 {
            color: #253b70;
            margin-top: 40px;
        }

        .calculator {
            background-color: white;
            width: 300px;
            margin: 30px auto;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 5px 15px gray;
        }

        #display {
            width: 90%;
            height: 50px;
            font-size: 25px;
            text-align: right;
            margin-bottom: 15px;
            padding: 5px;
            border: 2px solid #9bb8e8;
            border-radius: 8px;
        }

        button {
            width: 55px;
            height: 50px;
            margin: 4px;
            font-size: 20px;
            border: none;
            border-radius: 8px;
            background-color: #dce8ff;
            cursor: pointer;
        }

        button:hover {
            background-color: #a5c3f5;
        }

        .operator {
            background-color: #ffbd69;
        }

        .equal {
            background-color: #69d6a5;
        }

        .clear {
            background-color: #ff8c8c;
        }
    </style>
</head>

<body>

    <h1>MY CALCULATOR</h1>

    <div class="calculator">

        <input type="text" id="display" readonly>

        <br>

        <button class="clear" onclick="clearDisplay()">C</button>
        <button onclick="deleteLast()">⌫</button>
        <button class="operator" onclick="addValue('/')">/</button>
        <button class="operator" onclick="addValue('*')">*</button>

        <br>

        <button onclick="addValue('7')">7</button>
        <button onclick="addValue('8')">8</button>
        <button onclick="addValue('9')">9</button>
        <button class="operator" onclick="addValue('-')">-</button>

        <br>

        <button onclick="addValue('4')">4</button>
        <button onclick="addValue('5')">5</button>
        <button onclick="addValue('6')">6</button>
        <button class="operator" onclick="addValue('+')">+</button>

        <br>

        <button onclick="addValue('1')">1</button>
        <button onclick="addValue('2')">2</button>
        <button onclick="addValue('3')">3</button>
        <button class="equal" onclick="calculate()">=</button>

        <br>

        <button onclick="addValue('0')">0</button>
        <button onclick="addValue('.')">.</button>

    </div>

    <script>

        function addValue(value) {
            document.getElementById("display").value += value;
        }

        function clearDisplay() {
            document.getElementById("display").value = "";
        }

        function deleteLast() {
            let display = document.getElementById("display");
            display.value = display.value.slice(0, -1);
        }

        function calculate() {
            let display = document.getElementById("display");

            try {
                if (!/^[0-9+\-*/.() ]+$/.test(display.value)) {
                    throw new Error("Invalid");
                }

                let result = Function(
                    '"use strict"; return (' + display.value + ')'
                )();

                if (!Number.isFinite(result)) {
                    throw new Error("Invalid");
                }

                display.value = result;

            } catch {
                display.value = "Error";
            }
        }

    </script>

</body>
</html>
'''


## OUTPUT
## ![alt text](<Screenshot 2026-12-13 132004.png>)
## ![alt text](<Screenshot 2026-12-13 131459.png>)

## RESULT
Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

