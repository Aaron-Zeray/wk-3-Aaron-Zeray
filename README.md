# wk-3-Aaron-Zeray# Discount Calculator

## Description

This Python program calculates the final price of an item after applying a discount.  
The program prompts the user to enter the **original price** of an item and the **discount percentage**.

- If the discount is **20% or higher**, the discount is applied.
- If the discount is **less than 20%**, the original price is returned.

---

## Function

### `calculate_discount(price, discount_percent)`

- **Parameters**:
  - `price` (float): Original price of the item
  - `discount_percent` (float): Discount percentage
- **Returns**:
  - Final price after applying the discount (or original price if discount < 20%)
- **Logic**:
  - Applies the discount only if it is 20% or higher.

---

## How to Use

1. Make sure you have Python installed on your computer.
2. Save the code in a file named `discount.py`.
3. Open a terminal and navigate to the folder containing `discount.py`.
4. Run the program:

```bash
python discount.py
5 Enter the original price and discount percentage when prompted.

6 The program will print either the discounted price or the original price.
```
