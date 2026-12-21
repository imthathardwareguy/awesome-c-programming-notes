# Programming exercises

### Exercise 1:
*Write a program that accepts a date from the user in the form mm/dd/yyyy and then displays it in the form yyyymmdd:*

*Enter a date (mm/dd/yyyy): 2/17/2011*

*You entered the date 20110217*

**Code**
```c
#include <stdio.h>
int main (void) {
	int month, date, year;
	printf("Enter a date (mm/dd/yyyy) : ");
	scanf("%d/%d/%d", &month, &date, &year);
	printf("%d%02d%02d", year, month, date);
	
	return 0;
}
```

### Exercise 2:
*Write a program that formats product information entered by the user. A session with the program should look like this:*

*Enter item number: 583*

*Enter unit price: 13.5*

*Enter purchase date (mm/dd/yyyy): 10/24/2010*
```text

Item	Unit 	 Purchase

		Price 	 Date

583	    $13.50  10/24/2010
```

*The item number and date should be left justified; the unit price should be right justified. Allow dollar amounts up to $9999.99. Hint: Use tabs to line up the columns.*

**Code**
```c
#include <stdio.h>
int main (void) {
        int item, month, date, year;
        float price;
        printf("Enter item number: ");
        scanf("%d", &item);
        printf("Enter unit price: ");
        scanf("%f", &price);
        printf("Enter purchase date (mm/dd/yy): ");
        scanf("%d/%d/%d", &month, &date, &year);
        printf("Item\tUnit\tPurchase\n\tPrice\tDate\n%d\t$%4.2f\t%02d/%02d/%d", item, price, month, date, year);
        return 0;
}
```

### Exercise 3:
*Books are identified by an International Standard Book Number (ISBN). ISBNs assigned after January I. 2007 contain 13 digits, arranged in five groups, such as 978-0-393-97950-3. (Older ISBNs use 10 digits.) The first group (the GSI prefix) is currently either 978 or 979. The group identifier specifies the language or country of origin (for example. 0 and 1 are used in English-speaking countries). The publisher code identifies the publisher (393 is the code for W. W. Norton). The item number is assigned by the publisher to identify a specific book (97950 is the code for this book). An ISBN ends with a check digit that’s used to verify the accuracy of the preceding digits. Write a program that breaks down an ISBN entered by the user:*

*Enter ISBN: 978-0-393-97950-3*

*GSI prefix: 978*

*Group identifier: 0*

*Publisher code: 393*

*Item number: 97950*

*Check digit: 3*

*Note: The number of digits in each group may vary: you can't assume that groups have the lengths shown in this example. Test your program with actual ISBN values (usually found on the back cover of a book and on the copyright page).*

**Code**
```c
#include <stdio.h>
int main (void) {
	int gs1,groupid, publishcode, itemno, check; 
	printf("Enter ISBN: ");
	scanf("%d-%d-%d-%d-%d",&gs1, &groupid, &publishcode, &itemno, &check);
	printf("GS1 Prefix: %d\n", gs1);
	printf("Group ID: %d\n", groupid);
	printf("Published code: %d\n", publishcode);
	printf("Item Number: %d\n", itemno);
	printf("Check Digit: %d\n", check);

	return 0;
}
```

### Exercise 4:
*Write a program that prompts the user to enter a telephone number in the form (xxx) xxxxxxx and then displays the number in the form xxx.xxx.xxx:*

*Enter phone number [ (xxx) xxx-xxxx]: (404) 817-6900*

*You entered 404.817.6900*

**Code**
```c
#include <stdio.h>
int main (void) {
	int initnum, midnum, finnum;
	printf("Enter a phone number [(xxx) xxx-xxxx]: ");
	scanf("(%d) %d-%d", &initnum, &midnum, &finnum);
	printf("You entered: %d.%d.%d\n", initnum, midnum, finnum);
	
	return 0;
}
```

### Exercise 5:
*Write a program that asks the user to enter the numbers from I to 16 (in any order) and then displays the numbers in a 4 by 4 arrangement, followed by the sums of the rows, columns, and diagonals:*

*Enter the numbers from 1 to 16 in any order:*

*16 3 2 13 5 10 11 8 9 6 7 12 4 15 14 1*

**Code**
```c
#include <stdio.h>
int main (void) {
	int n1, n2, n3, n4, n5, n6, n7, n8, n9, n10, n11, n12, n13, n14, n15, n16;
	int row1, row2, row3, row4;
	int col1, col2, col3, col4;
	int dig1,dig2;
	
	printf(" Enter numbers between 1-16 in any order(seperating with a space): ");
	scanf("%d %d %d %d %d %d %d %d %d %d %d %d %d %d %d %d", 
	&n1, &n2, &n3, &n4, &n5, &n6, &n7, &n8, &n9, &n10, &n11, &n12, &n13, &n14, &n15, &n16);
	printf("%d %d %d %d\n%d %d %d %d\n%d %d %d %d\n%d %d %d %d\n", 
	n1, n2, n3, n4, n5, n6, n7, n8, n9, n10, n11, n12, n13, n14, n15, n16);
	row1 = n1 + n2 + n3 + n4;
	row2 = n5 + n6 + n7 + n8;
	row3 = n9 + n10 + n11 + n12;
	row4 = n13 + n14 + n15 + n16;
	
	col1 = n1 + n5 + n9 + n13;
	col2 = n2 + n6 + n10 + n14;
	col3 = n3 + n7 + n11 + n15;
	col4 = n4 + n8 + n12 + n16;
	
	dig1 = n1 + n6 + n11 + n16;
	dig2 = n4 + n7 + n10 + n13;

	printf("Sum of Rows: %d %d %d %d\n", row1, row2, row3, row4);
	printf("Sum of Columns: %d %d %d %d\n", col1, col2, col3, col4);
	printf(" Sum of Diagonals: %d %d\n", dig1, dig2);
	
	return 0;
}
```
