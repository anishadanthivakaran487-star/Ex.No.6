
# Ex.No.6 AI-Assisted Programming and Debugging

## Date: 10.12.2026
## Register No.: 212225230017

## Aim:
To write and implement programs using AI tools and understand how AI helps in code generation, debugging, optimization, complexity analysis, and unit testing.

## AI Tools Required:
- ChatGPT
- Google Gemini
- GitHub Copilot

## Explanation:
In this experiment, AI tools are used to generate programs in Python, C, and Java. The generated programs are checked for errors, optimized, and tested. The results of AI-assisted coding are compared with manual coding.

## Experiment:

### 1. Task:
Write a program to find the largest number in a list of numbers.

### 2. Python Code:
```python
numbers = [10, 25, 15, 40, 30]
largest = max(numbers)
print("Largest number:", largest)
```

### 3. C Code:
```c
#include <stdio.h>

int main() {
    int numbers[] = {10, 25, 15, 40, 30};
    int largest = numbers[0];

    for (int i = 1; i < 5; i++) {
        if (numbers[i] > largest)
            largest = numbers[i];
    }

    printf("Largest number: %d", largest);
    return 0;
}
```

### 4. Java Code:
```java
public class Main {
    public static void main(String[] args) {
        int[] numbers = {10, 25, 15, 40, 30};
        int largest = numbers[0];

        for (int i = 1; i < numbers.length; i++) {
            if (numbers[i] > largest)
                largest = numbers[i];
        }

        System.out.println("Largest number: " + largest);
    }
}
```

### 5. Prompt Used:
"Act as an experienced programmer. Generate a simple program to find the largest number in a list using Python, C, and Java. Check for errors, suggest improvements, explain time complexity, and provide test cases."

### 6. Code Analysis:

- **Bug Identification:** Check for empty lists or arrays before accessing elements.
- **Code Optimization:** Use simple loops and built-in functions where suitable.
- **Time Complexity:** O(n), because each element is checked once.
- **Space Complexity:** O(1) auxiliary space for the C and Java approaches.

### 7. Unit Test Cases:

| Input | Expected Output |
|---|---|
| 10, 25, 15 | 25 |
| 5, 8, 12 | 12 |
| 40, 20, 10 | 40 |
| 7, 7, 7 | 7 |

### 8. Manual Coding vs AI-Assisted Coding:

| Manual Coding | AI-Assisted Coding |
|---|---|
| Code is written manually. | AI generates code from prompts. |
| Debugging takes more time. | AI can suggest bug fixes. |
| Requires programming knowledge. | Helps understand code easily. |

## Deliverable:
Code quality analysis comparing manually written code and AI-generated code.

## Conclusion:
AI tools help generate, debug, optimize, and test programs. This experiment demonstrates how AI-assisted programming can make coding easier and improve productivity.

## Result:
The corresponding prompt is executed successfully.
