# Ex.No.6 AI-Assisted Programming and Debugging

# Date:7/12/2026
# Register no. 212225050021
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

#AI Tools Required:

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

Code quality analysis.

# EXPERIMENT 6: AI-ASSISTED PROGRAMMING AND DEBUGGING


## AIM

To write and implement programs using Python, C, and Java with the assistance of multiple AI tools, compare their generated outputs, identify programming errors, optimize the code, analyze time complexity, and generate unit tests for an engineering application.

## AI TOOLS REQUIRED

1. ChatGPT – For code generation, debugging, and optimization.
2. Google Gemini – For alternative code generation and code analysis.
3. Google Colab / Online Compiler – For executing and testing programs.
4. GitHub – For storing and documenting the source code.

## APPLICATION SELECTED

**AI-Assisted EV Battery Monitoring and Fault Detection System**

### 1. Problem Description

Electric vehicles use rechargeable batteries to supply power to their motors. Continuous monitoring of battery voltage is important to identify abnormal conditions.

This experiment develops a simple battery monitoring program that accepts battery voltage as input and identifies whether the battery condition is NORMAL, LOW, or HIGH.

The same problem is implemented using Python, C, and Java with the help of AI tools.

---

## 2. PERSONA-BASED PROMPT GENERATION

### Prompt 1 – Programmer Persona

"You are an experienced Electrical and Electronics Engineering software developer specializing in electric vehicle battery management systems. Develop a simple and efficient program that monitors EV battery voltage and identifies its condition. The program should accept voltage as input and classify it into three categories: LOW (below 36V), NORMAL (36V to 48V), and HIGH (above 48V). Generate the solution in Python, C, and Java. Include proper input validation, readable code, and meaningful output."

### Prompt 2 – Debugging Persona

"You are a professional software debugging engineer. Analyze the generated EV battery monitoring programs, identify possible logical errors and invalid input conditions, and suggest corrections. Ensure that the voltage classification is accurate."

### Prompt 3 – Code Optimization Persona

"You are a software optimization expert. Improve the generated programs by reducing unnecessary statements, improving readability, and maintaining accurate voltage classification. Explain the time and space complexity."

### Prompt 4 – Unit Testing Persona

"You are a software testing engineer. Generate test cases for the EV battery monitoring program, including normal voltage, low voltage, high voltage, boundary values, and invalid inputs. Explain the expected results."

---

## 3. PYTHON PROGRAM

### Code

```python
def monitor_battery(voltage):

    if voltage < 0:
        return "Invalid voltage"

    elif voltage < 36:
        return "LOW"

    elif voltage <= 48:
        return "NORMAL"

    else:
        return "HIGH"


try:
    voltage = float(input("Enter battery voltage: "))
    result = monitor_battery(voltage)
    print("Battery Condition:", result)

except ValueError:
    print("Invalid input! Enter a numeric value.")
```

### Sample Output

```text
Enter battery voltage: 42
Battery Condition: NORMAL
```

---

## 4. C PROGRAM

### Code

```c
#include <stdio.h>

int main()
{
    float voltage;

    printf("Enter battery voltage: ");
    scanf("%f", &voltage);

    if (voltage < 0)
    {
        printf("Invalid voltage");
    }
    else if (voltage < 36)
    {
        printf("Battery Condition: LOW");
    }
    else if (voltage <= 48)
    {
        printf("Battery Condition: NORMAL");
    }
    else
    {
        printf("Battery Condition: HIGH");
    }

    return 0;
}
```

### Sample Output

```text
Enter battery voltage: 30
Battery Condition: LOW
```

---

## 5. JAVA PROGRAM

### Code

```java
import java.util.Scanner;

public class BatteryMonitor {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter battery voltage: ");

        if (!sc.hasNextDouble()) {
            System.out.println("Invalid input!");
            sc.close();
            return;
        }

        double voltage = sc.nextDouble();

        if (!Double.isFinite(voltage) || voltage < 0) {
            System.out.println("Invalid voltage");
        }
        else if (voltage < 36) {
            System.out.println("Battery Condition: LOW");
        }
        else if (voltage <= 48) {
            System.out.println("Battery Condition: NORMAL");
        }
        else {
            System.out.println("Battery Condition: HIGH");
        }

        sc.close();
    }
}
```

### Sample Output

```text
Enter battery voltage: 50
Battery Condition: HIGH
```

---

## 6. OUTPUT COMPARISON USING MULTIPLE AI TOOLS

The same problem was given to ChatGPT and Google Gemini using the programmer persona prompt.

| Evaluation Criteria | ChatGPT | Google Gemini |
|---|---|---|
| Code generation | Generated Python, C, and Java solutions | Generated alternative implementations |
| Code structure | Used conditional statements | Used conditional statements |
| Readability | Clear and beginner-friendly | Clear and structured |
| Error handling | Included input validation | Suggested input validation |
| Debugging | Identified boundary conditions | Suggested logical corrections |
| Optimization | Reduced unnecessary code | Improved code organization |

### Analysis

Both AI tools were able to generate programs for the same EV battery monitoring application.

ChatGPT provided a structured explanation along with the programs, while Gemini provided an alternative implementation and debugging suggestions.

Comparing the two outputs helped in understanding different coding approaches and selecting a suitable solution.

---

## 7. BUG IDENTIFICATION AND DEBUGGING

During code analysis, the following possible errors were identified:

| Bug | Description | Correction |
|---|---|---|
| Boundary error | 36V was incorrectly classified as LOW | Changed the condition to voltage < 36 |
| Upper limit error | 48V was incorrectly classified as HIGH | Used voltage <= 48 |
| Negative input | Negative voltage was accepted | Added negative voltage validation |
| Invalid input | Text input caused an error | Added input validation |

### Debugging Example

**Incorrect condition:**

```python
elif voltage <= 36:
    print("LOW")
```

**Corrected condition:**

```python
elif voltage < 36:
    print("LOW")
```

The correction ensures that exactly 36V is classified as NORMAL.

---

## 8. CODE OPTIMIZATION

The original approach can be improved by:

1. Using simple if-elif-else conditions.
2. Avoiding repeated comparisons.
3. Using meaningful variable names.
4. Adding input validation.
5. Keeping the program modular through functions.

The optimized Python program uses a separate function called `monitor_battery()` to classify voltage. This makes the program easier to test, reuse, and maintain.

---

## 9. TIME AND SPACE COMPLEXITY ANALYSIS

The program uses a fixed number of conditional statements to classify the battery voltage.

| Programming Language | Time Complexity | Space Complexity |
|---|---|---|
| Python | O(1) | O(1) |
| C | O(1) | O(1) |
| Java | O(1) | O(1) |

**Explanation:**

- Time Complexity O(1): The program performs a fixed number of comparisons regardless of the input value.
- Space Complexity O(1): Only a fixed amount of additional memory is required.

Therefore, all three implementations have constant time and space complexity.

---

## 10. UNIT TESTING

The following test cases are used to verify the correctness of the program.

| Test Case | Input Voltage | Expected Output |
|---|---:|---|
| TC01 | 25V | LOW |
| TC02 | 35V | LOW |
| TC03 | 36V | NORMAL |
| TC04 | 42V | NORMAL |
| TC05 | 48V | NORMAL |
| TC06 | 50V | HIGH |
| TC07 | -5V | Invalid voltage |
| TC08 | ABC | Invalid input |

### Python Unit Testing Code

```python
import unittest

def monitor_battery(voltage):

    if voltage < 0:
        return "Invalid voltage"
    elif voltage < 36:
        return "LOW"
    elif voltage <= 48:
        return "NORMAL"
    else:
        return "HIGH"


class TestBatteryMonitor(unittest.TestCase):

    def test_low_voltage(self):
        self.assertEqual(monitor_battery(25), "LOW")

    def test_normal_voltage(self):
        self.assertEqual(monitor_battery(42), "NORMAL")

    def test_high_voltage(self):
        self.assertEqual(monitor_battery(50), "HIGH")

    def test_lower_boundary(self):
        self.assertEqual(monitor_battery(36), "NORMAL")

    def test_upper_boundary(self):
        self.assertEqual(monitor_battery(48), "NORMAL")

    def test_negative_voltage(self):
        self.assertEqual(monitor_battery(-5), "Invalid voltage")


if __name__ == "__main__":
    unittest.main()
```

### Expected Testing Result

```text
Ran 6 tests

OK
```

---

## 11. MANUAL CODING VS AI-ASSISTED CODING

| Criteria | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Code generation | Written independently | Generated using prompts |
| Development time | Requires more time initially | Faster initial development |
| Debugging | Errors identified manually | AI suggests possible errors |
| Optimization | Requires programming knowledge | AI suggests improvements |
| Testing | Test cases written manually | AI generates test cases |
| Learning | Improves independent coding skills | Helps understand different approaches |
| Accuracy | Depends on programmer | Requires human verification |

### Discussion

Manual coding helps programmers develop logical thinking and problem-solving skills. However, it may take more time to identify errors and optimize the program.

AI-assisted coding makes development faster by generating code, identifying possible bugs, and suggesting improvements. However, AI-generated code may contain errors and must be tested before implementation.

Combining manual programming knowledge with AI assistance provides a more effective development approach.

---

## 12. CODE QUALITY ANALYSIS

The three programs were evaluated based on the following parameters:

| Quality Parameter | Analysis |
|---|---|
| Correctness | All programs follow the same voltage classification rules |
| Readability | Simple variable names and conditional statements are used |
| Maintainability | The classification logic can be modified easily |
| Efficiency | All programs execute in constant time |
| Reliability | Input validation and boundary testing improve reliability |
| Reusability | The Python function can be reused in other battery monitoring applications |

**Overall Analysis:**

AI tools helped generate programs in three different programming languages for the same engineering problem. Comparing the outputs improved the understanding of programming structures, debugging methods, code optimization, and software testing.

The experiment also demonstrated that AI-generated code should be reviewed and verified before using it in practical engineering applications.

---

## CONCLUSION

This experiment demonstrated the use of multiple AI tools for programming and debugging an EV battery monitoring application using Python, C, and Java. Different AI-generated outputs were compared, and possible bugs were identified and corrected. Code optimization, complexity analysis, and unit testing were also performed. The experiment showed that AI-assisted programming reduces development time and supports efficient debugging, while manual verification is essential to ensure code accuracy and reliability.

## RESULT

The EV battery monitoring program was generated using Python, C, and Java with AI assistance. The generated codes were analyzed, debugged, optimized, and tested successfully. Thus, the experiment on AI-assisted programming and debugging was completed successfully.





