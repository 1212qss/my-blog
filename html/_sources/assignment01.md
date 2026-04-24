# Report Development Project Report
## Student Name ##:Sun Kai Yu
## Student ID ##: ZY2557208


## System Configuration

- **CPU Model**:[Intel(R) Core(TM) i5-10200H CPU @ 2.40GHz]
- **Memory Size**: [7.7Gi]
- **Operating System Version**:[Linux WIN-D6V8T888QUQ 6.6.87.2-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Thu Jun  5 18:30:46 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux]
- **Compiler Version**:[gcc (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0]
- **Python Version**:[Python 3.13.12]

## Implemation Details

## Python Language Implementation
- **Source Code**:import numpy as np 
                  A=np.array([[1,2,3],
                     [4,5,6],
                     [7,8,9]]) #define A matrix
                  B=np.array([[10,11,12],#define B matrix
                     [13,14,15],
                     [16,17,18]])
                  C=A@B #matrix multiply
                  return C
- **Execution Command**:#if the python script document is matrix.py .the answer is python matrix.py or python -m matrix

## Algorithm Verification
- **Correctness**:We compute the same multiplication using a different function — np.dot() or np.matmul()

## C Language Implementation and Performance Analysis (bonus)
-  **Source Code**:int main() {
    // Define matrices A and B
    int A[N][N] = {{1, 2, 3},
                   {4, 5, 6},
                   {7, 8, 9}};

    int B[N][N] = {{10, 11, 12},
                   {13, 14, 15},
                   {16, 17, 18}};

    int C[N][N] = {0};  


    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            for (int k = 0; k < N; k++)
                C[i][j] += A[i][k] * B[k][j];

    // Print result
    printf("A x B =\n");
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++)
            printf("%4d", C[i][j]);
        printf("\n");
    }

    return 0;
}
-  **Compilation Command**:gcc -o matrix matrix.c
-  **Execution Command**:./matrix
-  **Analysis**:C is faster than python. python is script language . c is complier language. run a python file,
you have to read it and complete it row by row.But,you run a c file,first you complier a c programme,and complete to 
run it.So,it's faster.

## Conclusion##: Through the assignment,i recognize linux operation system is more convenient than WIn System,especially in code task .And i have learned some knowledge about markdown file. The topic theme is used #. Sub theme is used ##. If you want write some note under sub topic, you could write -** .. .**. Finally,i compare the python programme with the C/C++ programme.

## References
http://10.62.192.92/software-technology/docs-2026/assignment-1/


