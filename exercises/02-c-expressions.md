1:
```c

#include <stdio.h>

int main(void) {
    int num, rev1, rev2;
    printf("Num: ");
    scanf("%d", &num);
    printf("Num is: %d\n", num);

    rev1 = num % 10;
    rev2 = num / 10;

    printf("Rev is: %d%d\n", rev1, rev2);
    return 0;
}
```

2:

```c
#include <stdio.h>

int main(void) {
    int num, rev1, rev2, rev3;
    printf("Num: ");
    scanf("%d", &num);
    printf("Num is: %d\n", num);

    rev1 = num % 10;
    num /= 10;
    rev2 = num % 10;
    rev3 = num / 10;

    printf("Rev is: %d%d%d\n", rev1, rev2, rev3);

    return 0;
}
```

3:

```c

#include <stdio.h>

int main(void) {
    int d1, d2, d3;
    printf("Add first digit:");
    scanf("%d", &d1);
    printf("Add second digit:");
    scanf("%d", &d2); 
    printf("Add third digit:");
    scanf("%d", &d3);
    printf("Num is: %d%d%d\n", d1, d2, d3);
    printf("Rev is: %d%d%d\n", d3, d2, d1);

    return 0;
}
```

4:

```c
#include <stdio.h>

int main(void) {
    int num, r1, r2, r3, r4, r5;

    printf("Enter a number between 0 and 32767: ");
    scanf("%d", &num);

    r1 = num % 8;
    num /= 8;

    r2 = num % 8;
    num /= 8;

    r3 = num % 8;
    num /= 8;

    r4 = num % 8;
    num /= 8;

    r5 = num % 8;

    printf("In octal, your number is: %d%d%d%d%d\n", r5, r4, r3, r2, r1);

    return 0;
}
```

5:

```c
#include <stdio.h>
 
int main(void) {
	int d, i1, i2, i3, i4, i5, j1, j2, j3, j4, j5,
        first_sum, second_sum, total;
	printf("Enter the 11 digits of upc check: ");
	scanf("%1d%1d%1d%1d%1d%1d%1d%1d%1d%1d%1d", &d, &i1, &i2, &i3, &i4, &i5, &j1, &j2, &j3, &j4, &j5);
	

	first_sum = d + i2 + i4 + j1 + j3 + j5;
	second_sum = i1 + i3 + i5 + j2 + j4;
	total = 3 * first_sum + second_sum;
	
	printf("Check digit: %d\n",  9 - ((total - 1) % 10));
	
	return 0;
}

```



