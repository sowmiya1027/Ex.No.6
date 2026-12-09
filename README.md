# Ex.No.6 AI-Assisted Programming and Debugging
## Name: Sowmiya R
## Reg No: 212225040420

# Aim: 
To write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

# AI Tools Required:
- ChatGpt
- Gemini

# Objective

- To learn how to use multiple Artificial Intelligence (AI) tools for programming tasks such as code generation, API integration, debugging, optimisation, and testing.
- The objective is to design effective prompts to generate programs in Python, C, and Java, identify logical and runtime errors, improve code efficiency, analyse time and space complexity, and generate unit test cases.
- Additionally, this exercise aims to compare manually written code with AI-generated code based on correctness, readability, efficiency, reliability, and maintainability.


# Problem Statement:
Develop a program to calculate the total marks, average marks, and grade of a student based on five subject marks.
**Conditions:**

- Each subject mark must be between 0 and 100.
- Calculate the total and average.
- Assign grades based on the average:
  - 90 and above – A
  - 75 to 89 – B
  - 50 to 74 – C
  - Below 50 – Fail

# Program Generation Using  AI :

## Python Program

## AI Prompt:

Act as an expert Python programmer.Develop a Python program to calculate the total marks, average marks, and grade of a student using five subject marks.
Requirements:

1. Accept five subject marks.
2. Validate that each mark is between 0 and 100.
3. Calculate total and average.
4. Assign grades using conditional statements.
5. Display the total, average, and grade.
6. Explain the program line by line and provide sample output.

## AI-generated code:

```
marks = [85, 90, 78, 88, 95]
total = sum(marks)
average = total / len(marks)
if average >= 90:
    grade = "A"
elif average >= 75:
    grade = "B"
elif average >= 50:
    grade = "C"
else:
    grade = "Fail"
print("Total Marks:", total)print("Average:", average)print("Grade:", grade)
```

**Output:**

```
Total Marks: 436
Average: 87.2
Grade: B
```

### Explanation:

1. A list named `marks` stores five subject marks.
2. The `sum()` function calculates the total.
3. The `len()` function returns the number of subjects.
4. The average is calculated by dividing total marks by the number of subjects.
5. The `if-elif-else` statements assign the grade.
6. The `print()` statements display the results.

## C Program

## AI Prompt:

Act as an expert C programmer.
Write a C program to calculate the total, average, and grade of a student based on five subject marks.
Use an array, for loop, and if-else conditions. Validate the marks between 0 and 100. Include comments, output, and explanation.

## AI-generated code:

```
#include <stdio.h>

int main() {
    int marks[5], total = 0;
    float average;

    printf("Enter five subject marks:\n");

    for(int i = 0; i < 5; i++) {
        scanf("%d", &marks[i]);

        if(marks[i] < 0 || marks[i] > 100) {
            printf("Invalid marks");
            return 0;
        }

        total += marks[i];
    }

    average = total / 5.0;

    printf("Total Marks: %d\n", total);
    printf("Average: %.2f\n", average);

    if(average >= 90)
        printf("Grade: A");
    else if(average >= 75)
        printf("Grade: B");
    else if(average >= 50)
        printf("Grade: C");
    else
        printf("Grade: Fail");

    return 0;
}
```

**Output:**

```
Enter five subject marks:
85 90 78 88 95
Total Marks: 436
Average: 87.20
Grade: B
```

### Explanation:

1. The `stdio.h` header file supports input and output operations.
2. An integer array stores five subject marks.
3. A `for` loop accepts marks from the user.
4. An `if` condition validates the marks.
5. The total is calculated using an accumulator.
6. The average is calculated using floating-point division.
7. Conditional statements determine the grade.
8. The `printf()` function displays the result.

## Java Program

## AI Prompt:

Act as an expert Java programmer.Generate a Java program to calculate the total marks, average, and grade of a student using five subject marks.
Use an integer array, Scanner class, for loop, and if-else conditions. Include input validation, explanation, and sample output.

## AI-generated code:

```
import java.util.Scanner;

public class StudentMarks {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int[] marks = new int[5];
        int total = 0;
        double average;

        System.out.println("Enter five subject marks:");

        for(int i = 0; i < 5; i++) {

            marks[i] = sc.nextInt();

            if(marks[i] < 0 || marks[i] > 100) {
                System.out.println("Invalid marks");
                sc.close();
                return;
            }

            total += marks[i];
        }

        average = total / 5.0;

        System.out.println("Total Marks: " + total);
        System.out.println("Average: " + average);

        if(average >= 90)
            System.out.println("Grade: A");
        else if(average >= 75)
            System.out.println("Grade: B");
        else if(average >= 50)
            System.out.println("Grade: C");
        else
            System.out.println("Grade: Fail");

        sc.close();
    }
}
```

**Output:**

```
Enter five subject marks:
85 90 78 88 95
Total Marks: 436
Average: 87.2
Grade: B
```

### Explanation:

1. The Scanner class accepts input from the user.
2. An integer array stores five subject marks.
3. A loop reads each subject mark.
4. An if condition checks whether the marks are valid.
5. The total is calculated using `total += marks[i]`.
6. The average is calculated using floating-point division.
7. The if-else ladder assigns the appropriate grade.
8. The output statements display the calculated results.


## API Integration Using Python

## AI Prompt:

Act as an expert Python API developer.
Write a Python program using the requests library to connect to a REST API, retrieve JSON data, process the response, and display useful information.
Include exception handling and explain how API integration works.

## Python code:

```
import request
surl = "https://jsonplaceholder.typicode.com/users"
try:
    response = requests.get(url, timeout=10)
    response.raise_for_status()
    data = response.json()
    for user in data[:5]:
       print("Name:", user["name"])
       print("Email:", user["email"])
       print()except requests.exceptions.RequestException as e:
print("API Error:", e)
```

## Output (example):

```
Name: Leanne Graham
Email: Sincere@april.biz

Name: Ervin Howell
Email: Shanna@melissa.tv
```

## Explanation:

1. The `requests` library is imported.
2. The API URL specifies the external data source.
3. The `requests.get()` method sends an HTTP GET request.
4. The `raise_for_status()` method checks for HTTP errors.
5. The `json()` method converts the response into Python data.
6. The loop extracts and displays user information.
7. Exception handling manages API communication errors.

## How multiple AI tools help in API integration:

- ChatGPT can generate API request code.
- Gemini can suggest alternative API implementations.
- Both outputs can be compared for error handling, readability, and correctness.
- The selected solution can be tested by executing the API request.

# Identify Bugs

## AI Prompt:

Act as an expert C debugging engineer.
Analyse the following student marks calculation program.
Identify syntax errors, logical errors, and runtime errors. Explain the cause of each error and provide the corrected program.

## Example of a buggy C program:

```
#include <stdio.h>

int main() {

    int marks[] = {80, 90, 70, 60, 100};
    int total = 0;
    float average;

    for(int i = 0; i < 5; i++) {
        total += marks[i];
    }

    average = total / 5;

    printf("Average: %.2f", average);

    return 0;
}
```

## Bug identified:

The expression `total / 5` performs integer division because both operands are integers.
For the given marks, the total is 400, so this particular example still produces 80. However, fractional averages can be lost.

## Corrected code:

```
average = total / 5.0;
```

## Types of bugs AI can identify:

1. Syntax errors – Incorrect programming syntax.
2. Logical errors – Incorrect calculations or conditions.
3. Runtime errors – Errors occurring during execution.
4. Input errors – Invalid or unexpected user input.

## Advantages of AI-based debugging:

- Identifies errors quickly.
- Explains the causes of errors.
- Suggests corrected code.
- Reduces debugging time.
- Helps improve programming knowledge.

# Optimise Code

Code optimisation improves the efficiency, readability, and maintainability of a program without changing its expected functionality.

**AI Prompt:**

Act as an expert code optimisation engineer.
Optimise the student marks calculation program.
Requirements:

1. Avoid unnecessary memory usage.
2. Reduce unnecessary operations.
3. Improve code readability.
4. Maintain the same output.
5. Explain the improvements and complexity.

## Original Python code:

```
marks = [85, 90, 78, 88, 95]total = 0for i in range(len(marks)):    total = total + marks[i]average = total / len(marks)print("Total:", total)print("Average:", average)
```

## Optimised Python code:

```
marks = [85, 90, 78, 88, 95]total = sum(marks)average = total / len(marks)print("Total:", total)print("Average:", average)
```

## Output:

```
Total: 436
Average: 87.2
```

## Optimisation explanation:

1. The built-in `sum()` function replaces the manual accumulation loop.
2. The code becomes shorter and easier to understand.
3. Unnecessary indexing operations are removed.
4. The program maintains the same output.
5. Both approaches have O(n) time complexity, so this is mainly a readability improvement rather than an asymptotic performance improvement.

## Benefits of optimisation:

- Improves readability.
- Reduces unnecessary code.
- Improves maintainability.
- Helps reduce memory usage when unnecessary data storage is removed.
- Can improve execution performance when better algorithms are selected.

# Explain Time and Space Complexity

Time complexity measures how the execution time of an algorithm grows with input size.
Space complexity measures how much memory an algorithm requires.

For the student marks calculation program:

| Complexity        | Result | Explanation                                 |
| ----------------- | ------ | ------------------------------------------- |
| Best-case time    | O(n)   | All marks must be processed                 |
| Average-case time | O(n)   | Each mark is processed once                 |
| Worst-case time   | O(n)   | Each mark is processed once                 |
| Auxiliary space   | O(1)   | Only total and average variables are needed |

## Explanation:

- O(n): The program processes each subject mark once.
- O(1): A fixed number of additional variables is used.


# Generate Unit Tests

Unit testing verifies whether individual functions work correctly for different input conditions.

## AI Prompt:
Act as a software testing engineer.
Generate Python unit test cases for a student marks calculation program.
Include:

1. Normal marks.
2. All marks equal to zero.
3. All marks equal to 100.
4. Invalid marks above 100.
5. Negative marks.
6. Fractional average.
Provide the expected results and a Python unittest program.

## Test cases:

| Test case          | Input                   | Expected result       |
| ------------------ | ----------------------- | --------------------- |
| Normal marks       | 85, 90, 78, 88, 95      | Average 87.2, Grade B |
| Zero marks         | 0, 0, 0, 0, 0           | Average 0, Fail       |
| Full marks         | 100, 100, 100, 100, 100 | Average 100, Grade A  |
| Invalid marks      | 110, 80, 70, 60, 90     | Invalid marks         |
| Negative marks     | -10, 80, 70, 60, 90     | Invalid marks         |
| Fractional average | 81, 82, 83, 84, 86      | Average 83.2, Grade B |

## Python unit testing program:

```
import unittest
def calculate_grade(marks):
    if len(marks) != 5:
        raise ValueError("Enter exactly five marks")
    if any(mark < 0 or mark > 100 for mark in marks):
        raise ValueError("Marks must be between 0 and 100")
    total = sum(marks)
    average = total / 5

    if average >= 90:
        grade = "A"
    elif average >= 75:
        grade = "B"
    elif average >= 50:
        grade = "C"
    else:
        grade = "Fail"
    return total, average, grade

class TestStudentMarks(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(
            calculate_grade([85, 90, 78, 88, 95]),
            (436, 87.2, "B")
        )
    def test_zero(self):
        self.assertEqual(
            calculate_grade([0, 0, 0, 0, 0]),
            (0, 0.0, "Fail")
        )
    def test_full_marks(self):
        self.assertEqual(
            calculate_grade([100, 100, 100, 100, 100]),
            (500, 100.0, "A")
        )
    def test_invalid_marks(self):
        with self.assertRaises(ValueError):
            calculate_grade([110, 80, 70, 60, 90])
    def test_negative_marks(self):
        with self.assertRaises(ValueError):
            calculate_grade([-10, 80, 70, 60, 90])
    def test_fractional_average(self):
        self.assertEqual(
            calculate_grade([81, 82, 83, 84, 86]),
            (416, 83.2, "B")
        )
if __name__ == "__main__":
    unittest.main()
```

## Expected output:

```
Ran 6 tests

OK
```

## Explanation:

1. The `unittest` module performs unit testing.
2. The `calculate_grade()` function calculates the total, average, and grade.
3. Invalid marks are handled using `ValueError`.
4. The `assertEqual()` method compares actual and expected results.
5. The `assertRaises()` method checks whether an expected error occurs.
6. If all tests pass, the testing result displays OK.

## Comparison of Multiple AI Tools

| Criteria                         | ChatGPT                                                                                                  | Google Gemini                                                              |
| -------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **1. Correctness**               | Generates the correct total, average, and grade when the given conditions are followed.                  | Can also generate correct calculations and grade conditions.               |
| **2. Code readability**          | Provides structured code with meaningful variable names and explanations.                                | Provides readable code with comments and explanations.                     |
| **3. Efficiency**                | Uses loops and simple conditional statements to perform calculations efficiently.                        | Uses similar loops and conditional statements with efficient calculations. |
| **4. Input validation**          | Can check whether marks are between 0 and 100 and whether the required number of marks is entered.       | Can also generate validation conditions to prevent invalid marks.          |
| **5. Error handling**            | Can handle invalid marks using conditional checks or exceptions.                                         | Can suggest error handling for invalid input and unexpected values.        |
| **6. Time and space complexity** | For five fixed subjects, time complexity is O(1) and auxiliary space is O(1) when using fixed variables. | Has the same complexity when implementing the same fixed-size solution.    |

# Manual Coding vs AI-Assisted Coding

| Criteria         | Manual Coding                  | AI-Assisted Coding             |
| ---------------- | ------------------------------ | ------------------------------ |
| Code generation  | Written independently          | Generated using prompts        |
| Development time | Generally takes more time      | Generally saves time           |
| Debugging        | Errors identified manually     | AI suggests corrections        |
| Optimisation     | Requires programming knowledge | AI suggests improvements       |
| Learning         | Improves logical thinking      | Provides explanations          |
| Accuracy         | Depends on programmer testing  | Requires verification          |
| Unit testing     | Created manually               | AI can generate test cases     |
| Documentation    | Written manually               | AI can generate documentation  |
| Problem solving  | Develops independent skills    | Provides alternative solutions |


# Code Quality Analysis

| Quality factor  | Manual Coding                   | AI-Assisted Coding               |
| --------------- | ------------------------------- | -------------------------------- |
| Correctness     | Depends on programmer logic     | Must be verified through testing |
| Readability     | Depends on coding style         | AI can suggest readable code     |
| Efficiency      | Depends on algorithm knowledge  | AI suggests optimisations        |
| Reliability     | Requires manual testing         | AI can generate test cases       |
| Maintainability | Depends on code structure       | AI can improve code structure    |
| Error handling  | Implemented manually            | AI suggests error handling       |
| Reusability     | Depends on programming approach | AI suggests reusable functions   |

**Overall code quality analysis:**

- The programs generated using AI tools provide a useful starting point for software development. Python offers simple syntax, C provides direct control over program execution, and Java provides a structured programming approach.
- AI tools help reduce development time, identify bugs, improve readability, and generate test cases. However, generated programs must be verified to ensure correctness and reliability.
- Comparing ChatGPT and Gemini also helps identify alternative programming approaches and select suitable solutions.
- Combining manual programming knowledge with AI assistance improves overall code quality.

## Conclusion

AI-assisted programming and debugging help developers generate programs in different programming languages, integrate with APIs, identify bugs, optimise code, analyse complexity, and generate unit tests.
In this experiment, a student marks analysis program was implemented using Python, C, and Java. Multiple AI tools were used to generate and compare programming solutions. API integration was demonstrated using Python requests.
The experiment showed that AI assistance improves development productivity, while manual coding develops independent logical thinking and problem-solving skills.
Therefore, combining manual coding with multiple AI tools helps improve programming efficiency, code quality, and software reliability.


## Result:

The student marks analysis program was generated and implemented using Python, C, and Java. API integration, debugging, optimisation, complexity analysis, and unit testing were demonstrated. The code quality of manual and AI-assisted programming approaches was analysed successfully.
