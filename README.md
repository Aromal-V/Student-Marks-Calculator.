def main():
    # 1. Accept marks for three subjects from the user
    math_marks = float(input("Enter Mathematics marks: "))
    python_marks = float(input("Enter Python marks: "))
    chemistry_marks = float(input("Enter Chemistry marks: "))

    # 2. Calculate total marks
    total = math_marks + python_marks + chemistry_marks

    # 3. Calculate average marks
    average = total / 3

    # 4. Assign grade based on average
    if average >= 80:
        grade = "A"
    elif average >= 60:
        grade = "B"
    else:
        grade = "C"

    # 5. Display total, average, and grade
    print("\n--- Student Result ---")
    print(f"Total Marks:   {total:.2f}")
    print(f"Average Marks: {average:.2f}")
    print(f"Grade:         {grade}")


if __name__ == "__main__":
    main()
