# Sum-of-First-N-Natural-Numbers
Takes an integer n as input and calculates the sum of first n natural numbers using the direct formula.


//Q8: Write a program to find and display the sum of the first n natural numbers.

#include <stdio.h>

int main(){

  int n, sum;

  printf("Enter the value of n");
    scanf("%d", &n);

  sum=(n*(n+1))/2;

printf("The value of n numbers is=%d", sum);

return 0;

}
