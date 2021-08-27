# OverTheWire: Leviathan Walkthrough
We will discuss Leviathan game walkthrough ,This wargame doesn't require any knowledge about programming - just a bit of common
sense and some knowledge about basic *nix commands .
* ssh Connection
* level0
* level1
* level2
* level3
* level4
* level5
* level6
* level7
## ssh connection ``ssh user@host -p port``
  * first we have to establish ssh connection using ``ssh leviathan0@leviathan.labs.overthewire.org -p 2223`` and password ``leviathan0``
## level0
  * then let's use ``ls -la`` command to list files and directories.

  ![List Directories](https://user-images.githubusercontent.com/75753593/131196663-0b273faf-2a2a-45a9-95d1-3474616d3c7a.png)
  
  * If we changed direcory to ``.backup`` directory we will find `bookmarks.html` text file .
  * Let's ``grep`` to get any interesting data about next level `leviathan1` .

    ``cat bookmarks.html | grep leviathan1``
  * So we got the password of the next level .
## level1
  * ``ssh leviathan1@leviathan.labs.overthewire.org -p 2223`` and password ``rioGegei8m``
  *   we found elf executable file called `check`, let's execute it .
  *