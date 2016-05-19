# Layout
The main window will use the following layout:

<table>
<colgroup><col width="50"><col width="50"><col width="50"><col width="50"><col width="50"></colgroup>
<thead><tr><th>&nbsp;</th><th>0</th><th>1</th><th>2</th><th>3</th></tr></thead>
<tbody align="center">
<tr><th>0</th><td colspan="4">Display</td></tr>
<tr><th>1</th><td>AC</td><td>C</td><td>⁺/₋</td><td>÷</td></tr>
<tr><th>2</th><td>7</td><td>8</td><td>9</td><td>×</td></tr>
<tr><th>3</th><td>4</td><td>5</td><td>6</td><td>&ndash;</td></tr>
<tr><th>4</th><td>1</td><td>2</td><td>3</td><td>+</td></tr>
<tr><th>5</th><td colspan="2">0</td><td colspan="2">=</td></tr>
</tbody>
</table>

#Calculation Components
1. Display
  * This is what is displayed to the user of either their current input (left or right operand) or the result of the calculation (which is really the left operand).
  * **Default Value:** 0 or zero.
2. Left Operand register
  * Stores the left operand value for the calculation.
  * **Default Value:** 0 or zero.
3. Right Operand register
  * Stores the right operand value for the calculation.
  * **Default Value:** 0 or zero.
4. Operation register
  * Stores the operation for the calculation.
  * **Default Value:** None.
  * Possible Values: None, + (addition), &ndash; (subtraction), × (multiplication), or ÷ (division).
5. Entering Number flag
  * Stores whether or not the user is currently entering a number, i.e., they haven't selected the sign, equals, or an operation button.
  * **Default Value:** true.
6. 
2. State
  * This contains what part of the calculation the user is currently at.
  * **Default State:** Left Operand
  * **Possible States:**
    1. Initialize (before user input)
      * The left and right operand registers are set to their default values of zero.
      * The sign flag is set to false.
      * The result flag is set to false.
      * The operation register is set to none.
      * The display is set to the left operand.
      * The state is changed to "Left Operand".
    2. Left Operand
      * User selects:
        1. Digit button (0-9):
          * If the sign flag is false and result flag is false,
            * Multiplies the display by 10 and then adds the digit value to the display.
          * If the sign flag is true or the result flag is true,
            * Sets the sign flag to false.
            * Sets the result flag to false.
            * Sets the display to digit value.
        2. Sign button:
          * Sets the sign flag to true.
          * Multiplies the display by negative one (-1).
        3. Equals button:
          * Sets the result flag to true.
          * Stores the display to the left operand register.
        4. Operation button (+, &ndash;, ×, ÷):
          * Stores which operation button was selected in the operation register.
          * Sets the result flag to true.
          * The state is changed to "Right Operand".
    3. Right Operand
      * User selects:
        1. Digit button (0-9):
          * If the sign flag is false and result flag is false,
            * Multiplies the display by 10 and then adds the digit value to the display.
          * If the sign flag is true or the result flag is true,
            * Sets the sign flag to false.
            * Sets the result flag to false.
            * Sets the display to digit value.
        2. Sign button:
          * Sets the sign flag to true.
          * Multiplies the display by negative one (-1).
        3. Equals button:
          * Sets the result flag to true.
          * Stores the display into the right operand register.
          * Stores the result of the operation and the left and right operand registers into the left operand register.
          * Updates the display to the value in the left operand register.
          * Sets right operand register to zero (0).
          * Sets the operation to none.
          * Sets the sign register to false.
          * The state is changed to "Left Operand".
        4. Operation button (+, &ndash;, ×, ÷):
          * Stores which operation button was selected in the register.
          * Sets the result flag to true.
          * The state is changed to "Right Operand".
    3. Result
      * Displays the result of the calculation and updates the left operand to the result.
      * If the user selects one of the number digit buttons, then the left operand is cleared updated to the digit selected, and the state goes to Left Operand.
3. Left <a href="https://en.wikipedia.org/wiki/Operand" target="_blank">Operand</a>
  * This is the left input to the operation and is updated with the digit buttons and sign button.
  * **Default Value:** 0 or zero
4. Operation
  * This is the mathematical operation to be performed and is selected after the complete left operand is entered and upon selecting the operation button, the right operand is defaulted to the left operand's value.
  * **Default Operation:** None
5. Right Operand
  * This is the right input to the operation and is updated with the digit buttons and sign button, but only after an operation button is used.
  * **Default Value:** 0 or zero
  * This is set to the left operand value when the operation button is used.
6. Result
  * This is calculated when the user selects the equals button, which is the result of the current operands and operation. If there is no operation, then the result is just the left operand.
  * The result will just be the new left operand, but it will not replace the right operand.
7. Sign of a Number
  * When the user is done entering the number for the current operand, then the user may select the sign or "⁺/₋" button to toggle the sign of the entered number.
  * The sign of zero is neither positive nor negative and is always displayed with no sign.
  * Positive sign is not shown.
  * After the user selects the sign button and selects a digit button, then the current operand is cleared and updated with the selected digit.