Ice Cream Order Counter
📌 Description

This Python program counts ice cream orders by flavor.
The user enters a flavor 5 times, and the program keeps track of how many orders there are for each flavor.

🍨 Available Flavors

Vanilla

Chocolate

Strawberry

If the user enters a flavor that is not on the list, the program will display "Invalid flavor".

⚙️ How It Works

The program starts with counters set to 0 for each flavor.

A for loop runs 5 times to ask the user for a flavor.

The program increases the counter for the selected flavor.

After each input, it prints the current number of orders.

💻 Code
vanilla = 0   
chocolate = 0
strawberry = 0

for i in range(5):
    flavor = input("Enter the flavor you want (vanilla, chocolate, strawberry): ")

    if flavor == "vanilla":
        vanilla += 1
    elif flavor == "chocolate":
        chocolate += 1
    elif flavor == "strawberry":
        strawberry += 1
    else:
        print("Invalid flavor")

    print("Vanilla orders:", vanilla)
    print("Chocolate orders:", chocolate)
    print("Strawberry orders:", strawberry)
▶️ Example
Enter the flavor you want (vanilla, chocolate, strawberry): vanilla

Vanilla orders: 1
Chocolate orders: 0
Strawberry orders: 0
