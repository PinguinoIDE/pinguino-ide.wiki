# Pinguino IDE
____
* [Configure board] (#configure-board)
* [Compiling and Uploading code] (#compiling-and-uploading-code)
* [Documentation from wiki] (#documentation-from-wiki)
* [Library manager] (#library-manager)

___

## Configure board
The first thing that you must do before to program any Pinguino board is configure the IDE for your board.  
Go to menu **Settings >> Board configuration** and you should view a window where you can edit options for your own board and **Accept** configurations.  
![Pinguino IDE - Board configuration](https://lh6.googleusercontent.com/-dEB9sSRW9Pw/U_kejchTQ_I/AAAAAAAAHdc/FA4nowLs3OI/w408-h540-no/config.png)

## Compiling and Uploading code
### Compiling
Once it has configured the board that you will be used, you must compile your code, this can do it from menu **Pinguino >> Compile** or with **F5** key, and if the compilaction was successful the **Upload** option will be enabled, else, the error log will show errors and/or warnings.  
![](https://lh3.googleusercontent.com/-kZ-YftsJlNk/U_k6lGoC6YI/AAAAAAAAHeo/JmkZKO9OReg/w653-h521-no/compile1.png)
### Uploading
This option only will be enabled after a successful compilation, then you can upload your code to Pinguino, but first your board must be in bootloader mode (you could check how to set bootloader mode for your Pinguino).
![](https://lh3.googleusercontent.com/-VOMXtwwpnTs/U_k6ExB-QEI/AAAAAAAAHeU/IWA8ViFVF9Q/w713-h398-no/compile6.png)


## Documentation from wiki
With Pinguino IDE you can to consult the documentation from wiki, for this feature you need Internet access, in the menu **Help >> Wiki documentation** you can launch documentation and navigate by all Pinguino Libraries. 
Many libraries are not documented, please, [help us](http://wiki.pinguino.cc/index.php/Category:Libraries) with this work.

![](https://lh5.googleusercontent.com/-mB_3NVIwqXE/U_k8bk-CzoI/AAAAAAAAHfM/Hp9dsYjJUlk/w375-h586-no/wiki1.png)

## Library manager
For this feature you must have installed some of the follows requirements:
  * [gitpython] (https://pypi.python.org/pypi/GitPython)
  * [hgapi] (https://pypi.python.org/pypi/hgapi)
  * [pysvn] (http://pysvn.tigris.org/project_downloads.html)

This new feature allow to install and manage new libraries, from third party.

Go to menu **Pinguino >> Library manager** and you must get a window like follows:
![Library Manager](https://lh4.googleusercontent.com/-0ON58egWxOE/VBpiWM36RiI/AAAAAAAAHlc/qVB_RtPE3NQ/w917-h483-no/manager1.png)

Now we are going to install a new library from a git repository, we are going to use [this template](https://github.com/PinguinoIDE/pinguino-lib_template), so, we need the **Clone URL**, in this case is **[git@github.com:PinguinoIDE/pinguino-lib_template.git](git@github.com:PinguinoIDE/pinguino-lib_template.git)** via ssh or **[https://github.com/PinguinoIDE/pinguino-lib_template.git](https://github.com/PinguinoIDE/pinguino-lib_template.git)** via https.

####Adding source
We must add the source for the new library, in the tab (**Sources**) we can update it (via repository) and remove it.
  * Copy the **Clone URL** in the line edit.
  * Select **Git** option.
  * Click on **Add**.

![](https://lh6.googleusercontent.com/-WWoiAM8GhP0/VBpiWS1LFNI/AAAAAAAAHlo/n_37yZasx40/w917-h483-no/manager2.png)

####Managing libraries
In the next tab **Libraries** we can enable or disable the new library.
  * Check the library that you can enable.
  * Apply new changes.

![](https://lh3.googleusercontent.com/-mKRz_twVts8/VBpiW1TuFpI/AAAAAAAAHls/ZqhWY8AO0ec/w917-h483-no/manager4.png)

Now we can use the new library in the IDE, if the new library has examples, we can find them in file browser with the option **Third party libraries**.

![](https://lh6.googleusercontent.com/-f_e7YYe34tE/VBpnuHJE2II/AAAAAAAAHmU/tzwcGwbg-vQ/w474-h423-no/manager5.png)

![](https://lh6.googleusercontent.com/-eNmkLj2n_SY/VBpnf2cle0I/AAAAAAAAHmA/PSWD7MTxSW4/w1036-h583-no/manager6.png)
