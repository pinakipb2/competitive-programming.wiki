## ☄️ Setup
- For Competitive Programming, I am using Windows-10 (64-bit).
- IDE is [VS-Code](https://code.visualstudio.com>), and all the settings are synced using GitHub.
- For terminal I use [Git Bash](https://git-scm.com/download/win), which comes with git.

## 🚀 Steps to reproduce

Install [mingw](https://sourceforge.net/projects/mingw/), from the given link. Select all for installation. Click on `Installation` -> `Apply Changes`.

Set the path for Mingw bin in environment variables.

Use `vim ~/.bash_profile` in git bash. Paste the following:
```bash
alias comp='function _comp() { g++ -std=c++17 -Wshadow -Wall -o "$1" "$1.cpp" -g; }; _comp'
alias cp='function _cp() { cd "C:\Users\PINAKI\Desktop\CP"; }; _cp'
```

Do `source ~/.bash_profile` to apply the changes to the current terminal.

Now write `cp` in terminal to reach CP folder (CP folder should be created in Desktop or wherever you want, same must be present in the alias).

Create `a.cpp` inside `CP` folder. Write `comp a` to compile `a.cpp`.

Write `./a` to execute it.

To take input from file use:

```bash
cat > a1
<paste the input> [press shift+ins for pasting in git bash] 
<ctrl+c>
```

Then write to run the program against the taken input:

```bash
./a < a1
```


### Happy Coding !! 😃