def convert():
    print("1. Meters → Kilometers")
    print("2. Kilograms → Grams")
    print("3. Celsius → Fahrenheit")
    choice = input("Choose (1/2/3): ")

    val = float(input("Enter value: "))
    if choice == "1":
        print(f"{val} m = {val/1000} km")
    elif choice == "2":
        print(f"{val} kg = {val*1000} g")
    elif choice == "3":
        print(f"{val}°C = {(val*9/5)+32}°F")
    else:
        print("Invalid choice!")

convert()
