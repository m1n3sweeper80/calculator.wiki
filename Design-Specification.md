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
  * This is what is displayed to the user of either their current input (left or right <a href="https://en.wikipedia.org/wiki/Operand" target="_blank">operand</a>) or the result of the calculation (which is really the left operand).
  * **Default Value:** 0 or zero.
2. Left Operand register
  * Stores the left operand value for the calculation.
  * **Default Value:** 0 or zero.
3. Right Operand register
  * Stores the right operand value for the calculation.
  * **Default Value:** 0 or zero.
4. Current Operand register
  * Stores the current operand, either left or right
  * **Default Value:** Left
5. Operation register
  * Stores the operation for the calculation.
  * **Default Value:** None.
  * Possible Values: None, + (addition), &ndash; (subtraction), × (multiplication), or ÷ (division).
6. Done Entering Number flag
  * Stores whether or not the user is done entering a number, i.e., they have selected the sign, equals, or an operation button.
  * **Default Value:** true.

#State Machine
1. Initialize (before user input)
  * The left and right operand registers are set to their default values of zero.
  * The current operand register is set to left.
  * The done entering number flag is set to false.
  * The operation register is set to none.
  * The display is set to the current operand.
  * The state is changed to "Left Operand".
2. Left Operand
  * User selects:
  1. Digit button (0-9):
    * If the done entering number flag is false,
      * Multiplies the current operand by 10 and then adds the selected digit value to the current operand.
    * If the done entering number flag is true,
      * Sets the done entering number flag to false.
      * Sets the current operand register to the selected digit value.
    * Updates the display to the current operand register.
  2. Sign button:
    * Sets the done entering number flag to true.
    * Multiplies the current operand register by negative one (-1).
    * Updates the display to the current operand register.
  3. Equals button:
    * Sets the done entering number flag to true.
  4. Operation button (+, &ndash;, ×, ÷):
    * Stores which operation button was selected in the operation register.
    * Sets the done entering number flag to true.
    * Sets the current operand register to right.
    * The state is changed to "Right Operand".
3. Right Operand
  * User selects:
  1. Digit button (0-9):
    * If the done entering number flag is false,
      * Multiplies the current operand by 10 and then adds the selected digit value to the current operand.
    * If the done entering number flag is true,
      * Sets the done entering number flag to false.
      * Sets the current operand register to the selected digit value.
    * Updates the display to the current operand register.
  2. Sign button:
    * Sets the done entering number flag to true.
    * Multiplies the current operand register by negative one (-1).
    * Updates the display to the current operand register.
  3. Equals button:
    * Sets the done entering number flag to true.
    * Stores the current operand value into the right operand register.
    * Calculates the operation with the left and right operands and stores the result in the left operand.
    * Sets the current operand register to left.
    * Updates the display with the current operand register.
    * The state is changed to "Left Operand".
  4. Operation button (+, &ndash;, ×, ÷):
    * Sets the done entering number flag to true.
    * Stores the current operand value into the right operand register.
    * Calculates the operation with the left and right operands and stores the result in the left operand.
    * Sets the current operand register to left.
    * Updates the display with the current operand register.
    * Stores which operation button was selected in the operation register.
    * Sets the current operand register to right.
    * The state is changed to "Right Operand".