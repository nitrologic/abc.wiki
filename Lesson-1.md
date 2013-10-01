Our first program is simple test to make sure we can build and run C programs.

 #include <stdio.h>

 int main()
 {
 	printf("Hello World!\n");
 	return 0;
 }

Our second program prints two lines of text and waits for user to press a key.

 #include <stdio.h>

 int main()
 {
 	printf("Hello World!\n");
 	printf("Press any key to end\n");
 	getchar();
 	return 0;
 }


