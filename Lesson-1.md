In Visual Studio C++ Express create a New Project and select Win32 Console Application, give it a name such as lesson 1, and under Application Settings unselect precompiled header.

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

In the next step we create a simple graphics object that has three methods that we can use to animate an ascii console.

Clear()
Text(int x,int y,char *text)
Show()

	#include <stdio.h>
	#include <conio.h>
	#include <math.h>

	#include <windows.h>

	// the Home() function moves the cursor to top left of console

	struct AsciiDisplay
	{
		int _width;
		int _height;
		int _span;
		char *_buffer;
		AsciiDisplay(int w,int h):_width(w),_height(h)
		{
			_span=_width+1;
			_buffer=(char*)malloc(_span*_height);
			Clear();
		}
		void Clear()
		{
			for(int i=0;i<_height;i++)
			{
				memset(_buffer+i*_span,32,_width);
				memset(_buffer+i*_span+_width,0,1);
			}
		}
		void Text(int x,int y,char *text)
		{
			if (y>=0 && y<_height) 
			{
				while(*text)
				{
					char c=*text;
					if(x>=0 && x<_width)
					{
						_buffer[y*_span+x]=c;
					}
					text++;
					x++;
				}
			}
		}
		void Show()
		{
			static COORD HomeCoord = {0,0};
			HANDLE StdOut = GetStdHandle(STD_OUTPUT_HANDLE);
			SetConsoleCursorPosition(StdOut,HomeCoord);
			for(int i=0;i<_height;i++)
			{
				printf("%s\r\n",_buffer+i*_span);
			}
		}
	};

	int main()
	{
		AsciiDisplay display(72,24);

		int frame=0;
		int key=0;			
		while (true)
		{
			if(_kbhit())
			{
				key=_getch();
			}

			if (key==27) break;

			display.Clear();
			
			for(int x=0;x<80;x++)
			{
				int y=12+(int)(10*sinf((frame+x)*0.1));
				display.Text(x,y,"*");
			}

			display.Text(10,10,"Hello Simon");

			display.Show();
		
			frame++;

			Sleep(32);
		}

		return 0;
	}
