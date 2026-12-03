# Ex.No.6 – AI-Assisted Programming and Debugging

# Aim

To write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights using multiple AI tools.

AI Tools Required

ChatGPT

Google Gemini

Claude AI

Python

VS Code

# Explanation

AI-assisted programming is the process of using Artificial Intelligence tools to generate, analyze, debug, and optimize computer programs. These tools help programmers write code, identify errors, improve efficiency, explain complexity, and generate unit tests.

In this experiment, the Persona Pattern is used by assigning AI tools the role of an experienced programmer. A cybersecurity-related application, Suspicious Login Activity Detection, is selected. The same programming task is given to multiple AI tools to generate code in Python, C, and Java.

The generated programs are analyzed by identifying bugs, optimizing the code, explaining time and space complexity, and generating unit tests. Finally, manual coding is compared with AI-assisted coding based on code quality and efficiency.

# Procedure

Step 1 – Generate Code Using Multiple AI Tools

Prompt Used:

"Act as an experienced software programmer. Develop a simple suspicious login activity detection program that accepts the number of failed login attempts and identifies whether the activity is suspicious. If the failed attempts are 3 or more, display 'Suspicious Activity Detected'; otherwise, display 'Normal Login Activity'. Generate the code in Python, C, and Java. Ensure that the code is simple and easy to understand."

1. Python Code – ChatGPT

Generated Code:

attempts = int(input("Enter failed login attempts: "))

if attempts >= 3:
    print("Suspicious Activity Detected")
else:
    print("Normal Login Activity")

Output:

Enter failed login attempts: 4
Suspicious Activity Detected

2. C Code – Gemini
```
Generated Code:

#include <stdio.h>

int main() {
    int attempts;

    printf("Enter failed login attempts: ");
    scanf("%d", &attempts);

    if (attempts >= 3) {
        printf("Suspicious Activity Detected\n");
    } else {
        printf("Normal Login Activity\n");
    }

    return 0;
}
```
Output:

Enter failed login attempts: 2
Normal Login Activity

3. Java Code – Claude AI

Generated Code:
```
import java.util.Scanner;

public class LoginDetection {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter failed login attempts: ");
        int attempts = sc.nextInt();

        if (attempts >= 3) {
            System.out.println("Suspicious Activity Detected");
        } else {
            System.out.println("Normal Login Activity");
        }

        sc.close();
    }
}
```
Output:

Enter failed login attempts: 5
Suspicious Activity Detected

Step 2 – Identify Bugs and Debug Code

Prompt Used:

"Act as a debugging expert. Analyze the generated suspicious login detection programs. Identify possible errors such as negative input values, invalid input, and incorrect conditions. Suggest corrections to improve program reliability."

Identified Issues:

Negative login attempts may produce incorrect results.

Non-numeric input may cause runtime errors.

Incorrect comparison operators may produce wrong authentication results.

Suggested Improvements:

Validate the input before processing.

Reject negative values.

Handle invalid input appropriately.

Use the correct threshold condition.

Step 3 – Optimize Code

Prompt Used:

"Act as a software optimization expert. Improve the suspicious login detection program by adding input validation, maintaining simple logic, and improving readability. Explain its time and space complexity."

Optimized Python Code:
```
def detect_activity(attempts):
    if attempts < 0:
        return "Invalid Input"

    if attempts >= 3:
        return "Suspicious Activity Detected"

    return "Normal Login Activity"


attempts = int(input("Enter failed login attempts: "))
print(detect_activity(attempts))
```
Output:

Enter failed login attempts: 3
Suspicious Activity Detected

Complexity Analysis:

Time Complexity: O(1), because the program performs a fixed number of comparisons.

Space Complexity: O(1), because it uses only a constant amount of additional memory.

Step 4 – Generate Unit Tests

Prompt Used:

"Act as a software testing engineer. Generate Python unit test cases for the suspicious login detection function. Test normal login activity, suspicious login activity, boundary conditions, and negative inputs."

Generated Code:
```
import unittest

def detect_activity(attempts):
    if attempts < 0:
        return "Invalid Input"

    if attempts >= 3:
        return "Suspicious Activity Detected"

    return "Normal Login Activity"


class TestLoginDetection(unittest.TestCase):

    def test_normal_activity(self):
        self.assertEqual(
            detect_activity(2),
            "Normal Login Activity"
        )

    def test_suspicious_activity(self):
        self.assertEqual(
            detect_activity(4),
            "Suspicious Activity Detected"
        )

    def test_boundary_condition(self):
        self.assertEqual(
            detect_activity(3),
            "Suspicious Activity Detected"
        )

    def test_negative_input(self):
        self.assertEqual(
            detect_activity(-1),
            "Invalid Input"
        )


if __name__ == "__main__":
    unittest.main()
```
Expected Output:

Ran 4 tests

OK

Step 5 – Compare Manual Coding and AI-Assisted Coding

| Criteria | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Code Generation | Written manually | Generated using AI |
| Debugging | Manual error detection | AI suggests corrections |
| Optimization | Manual improvements | AI suggests improvements |
| Unit Testing | Written manually | Generated using AI |
| Development Time | Takes more time | Saves time |
| Learning | Improves coding skills | Helps understand concepts |


Step 6 – Code Quality Analysis


| AI Tool | Language | Key Strength |
|---|---|---|
| ChatGPT | Python | Simple and readable code |
| Gemini | C | Clear implementation |
| Claude AI | Java | Structured code |


# Observations:

ChatGPT generated simple Python code with clear conditional logic.

Gemini generated a structured C program using standard input and output functions.

Claude AI generated Java code using the Scanner class for user input.

AI tools helped identify possible programming errors and suggest corrections.

Code optimization improved input validation and reliability.

Unit testing helped verify the program under different conditions.

# Conclusion

AI-assisted programming provides an effective way to generate, debug, and optimize programs using multiple AI tools. In this experiment, ChatGPT, Gemini, and Claude AI were used to generate suspicious login detection programs in Python, C, and Java.

The generated programs were analyzed for code quality, debugging, optimization, and complexity. Unit tests were also created to verify program correctness.

The experiment demonstrates that AI tools can reduce development effort, improve code readability, and support software testing. However, manually reviewing and testing AI-generated code is essential to ensure accuracy and reliability.

# RESULT

The AI-assisted programming and debugging experiment was successfully performed. Programs were generated using multiple AI tools, and debugging, code optimization, complexity analysis, and unit testing were carried out successfully.
Code quality analysis.


