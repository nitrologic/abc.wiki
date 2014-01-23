In Visual Studio C++ Express create a New Project and select Win32 Console Application, give it a name such as lesson 1, and under Application Settings unselect precompiled header.

Our first program is simple test to make sure we can build and run C programs. 

```cpp
	#include <stdio.h>
	
	int main()
	{
		printf("Hello World!\n");
		return 0;
	}
```
Our second program prints two lines of text and waits for user to press a key.

```cpp
	#include <stdio.h>

	int main()
	{
		printf("Hello World!\n");
		printf("Press any key to end\n");
		getchar();
		return 0;
	}
```
The next step is to learn to redraw the console window using some Windows magic

```cpp
	#include <stdio.h>
	#include <conio.h>
	#include <windows.h>

	// the Home() function moves the cursor to top left of console

	void Home()
	{
		COORD pos = {0,0};
		HANDLE output = GetStdHandle(STD_OUTPUT_HANDLE);
		SetConsoleCursorPosition(output, pos);
	}

	int main()
	{
		int frame=0;
		int key=0;			
		while (true)
		{
			if(_kbhit())
			{
				key=_getch();
			}

			if (key==27) break;

			Home();

			printf("hello, frame=%d key=%d  \n",frame,key);
			printf("press escape to end");
		
			frame++;
		}

		return 0;
	}
```


[Lesson 2](lesson-2)