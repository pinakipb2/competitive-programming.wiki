For Competitive Programming, I use Windows(64-bit). My favourite IDE is [VS-Code]. Along with it, I use [Cygwin] terminal.

I have customised my terminal for faster execution and smooth coding. I have edited ".bashrc" file in the Cygwin folder where it is installed.

I have added :
```

alias brc="source ~/.bashrc"

comp()
{
	read val;
	g++ -std=c++14 -Wshadow -Wall -o "$val" "$val.cpp" -O2 -Wno-unused-result;
}

home()
{
	cd "C:\Users\JohnDoe\Desktop";
}
```
Now you can just type home and will directly go to the desktop in the terminal.

I use [Competitive Programming Bot] to generate my files.

After writing the Cpp file, open the terminal and write : 
```
$ comp
<(name_of_file)(without .cpp)>
```
example for test.cpp: 
```
$ comp
test
```
After successful compilation, copy the input and write:
```
$ cat > in
<paste the input>
<ctrl+c>
```
Then write:
```
$ ./test < in
```
Your output will come to your screen.

Happy Coding !!






[VS-Code]: <https://code.visualstudio.com>
[Cygwin]: <https://www.cygwin.com>
[Competitive Programming Bot]: <https://github.com/pinakipb2/Competitive-Programming-Bot>
