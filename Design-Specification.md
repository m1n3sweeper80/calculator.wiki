# Layout
The main window will use the following layout:

| | 0 | 1 | 2 | 3 |
| ---: | :---: | :---: | :---: | :---: |
| **0** | Di | sp | la | y |
| **1** | AC | C | ⁺/₋ | ÷ |
| **2** | 7 | 8 | 9 | × |
| **3** | 4 | 5 | 6 | &ndash; |
| **4** | 1 | 2 | 3 | + |
| **5** | 0 | 0 | = | = |

The repeated zeros and equals are to signify that the button will span multiple columns for those buttons.

#Calculation Components
1. Display
  * This is what is displayed to the user of either their current input (left or right operand) or the result of the calculation (which is really the left operand).
  * **Default Value:** 0 or zero
2. State
  * This contains what part of the calculation the user is currently at.
  * **Default State:** Left Operand
  * **Possible States:**
    1. Left Operand
    2. Right Operand
  * This state should be indicated to the user in some manner.
3. Left [Operand](https://en.wikipedia.org/wiki/Operand)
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