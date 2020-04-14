So, you are using Vault for passwords/usernames. Heres some tips on using it.

First, You **MUST** have a folder where the program should store your programs. To edit the location of the folder, which you must do, go to line **66** and **86** in **Vault.java** and change the `"C:\\Users\\calvi\\Desktop\\Vault\\"` to the location you want. You **MUST** not change anything else. Just the String with the folder name. 

Now that you have the program all configured, you can start using it. To make a new account, you must fill out a password and username (at the bottom and top) to the desired values. Then click submit. (on the left) Once you have done that the program will prompt you to enter the Account name. Soon after it will ask for the encoding code. **NOTE:** If you forget this code, you will not be able to decode your accounts. I like to use one code for all my accounts. Then you are done. To open an account click open (on the right) and enter the Account name. This **MUST** be the same name you entered when you made the account. To find out the name just go into the folder that you configured earlier and type in the name without the '.csv', Then, enter the code and your password and username will appear. **Note:** as of Version 1.3, you cannot have `"null"` in your password or username. 

I hope you enjoy Vault!
# Calvin-Coding