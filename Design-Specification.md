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
5. Right Operand
  * This is the right input to the operation and is updated with the digit buttons and sign button, but only after an operation button
6. Result