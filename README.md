Discount Calculator

This is a simple Python program that calculates the final price of an item after applying a discount.

If the discount percentage is 20% or higher, the discount is applied.

If the discount percentage is less than 20%, no discount is applied and the original price is returned.

📌 Features

Accepts user input for original price and discount percentage.

Calculates the final price only if discount is ≥ 20%.

Provides clear output messages to the user.

🖥️ Code Example
def calculate_discount(price, discount_percent):
    if discount_percent >= 20:
        discount = price * (discount_percent / 100)
        final_price = price - discount
        return final_price
    else:
        return price

# Prompt user for inputs
price = float(input("Enter the original price: "))
discount_percent = float(input("Enter the discount percentage: "))

# Calculate final price
final_price = calculate_discount(price, discount_percent)

# Display result
if discount_percent >= 20:
    print(f"Final price after {discount_percent}% discount: {final_price}")
else:
    print(f"No discount applied. Price remains: {final_price}")

🚀 How to Run

Save the code in a file called discount_calculator.py.

Run the program in a terminal or command prompt:

python discount_calculator.py


Enter the original price and the discount percentage when prompted.

📊 Example Run
Enter the original price: 1000
Enter the discount percentage: 25
Final price after 25.0% discount: 750.0

Enter the original price: 500
Enter the discount percentage: 10
No discount applied. Price remains: 500.0

🛠️ Requirements

Python 3.x
