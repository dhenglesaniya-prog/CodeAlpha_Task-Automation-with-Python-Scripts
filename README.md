# CodeAlpha_Task-Automation-with-Python-Scripts
import re

try:
    with open("input.txt", "r") as file:
        data = file.read()

    emails = re.findall(r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}", data)

    with open("emails_output.txt", "w") as file:
        for email in emails:
            file.write(email + "\n")

    print("Emails extracted successfully!")

except FileNotFoundError:
    print("Error: input.txt file not found")

except PermissionError:
    print("Error: Close the file or check permission")
