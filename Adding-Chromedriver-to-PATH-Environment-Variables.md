# Mac/OSX Instructions

Download Chromedriver and put it in a folder

1. Create a .bash_profile file

```
nano ~/.bash_profile
```

2. Add the chromedriver folder to the path. Type the following line in the .bash_profile file:

```
export PATH="PATH_TO_YOUR_CHROME_DRIVER:$PATH"
```

3. Run the following command to reload the .bash_profile file:
```
source ~/.bash_profile
```

4. Test the command
```
chromedriver
```