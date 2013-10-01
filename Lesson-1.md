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

The next step is to learn to redraw the console window using some Windows magic

	#include <stdio.h>
	#include <conio.h>
	#include <windows.h>

	void home()
	{
		COORD pos = {0,0};
		HANDLE output = GetStdHandle(STD_OUTPUT_HANDLE);
		SetConsoleCursorPosition(output, pos);
	}

	int main()
	{
		int frame=0;

		char framebuffer[40][40]={0};
	
		while (true)
		{
			int key=0;
			
			if(_kbhit())
			{
				key=_getch();
			}

			if(key==1) break;

			home();

			printf("hello, frame=%d key=%d\n",frame,key);
			printf("bye");
	
	
			frame++;
		}

		return 0;
	}

