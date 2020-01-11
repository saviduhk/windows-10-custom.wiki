Welcome to the windows-10-customization wiki!

I first recommend you make a System Restore point before doing so.


Then grab the latest version of "UltraUXThemePatcher".
The patcher is not able to take ownership of the necessary files in "c:\windows\system32"
(uxtheme.dll, UXInit.dll, themeui.dll)

Taking Ownership
1. Open File Explorer, and then locate the file or folder you want to take ownership of.
2. Right-click the file or folder, click Properties 
![](https://i.imgur.com/jMu80WK.png)

3. and then click the Security tab.
![](https://i.imgur.com/NUB2qcb.png)

4. Click the Advanced button. The "Advanced Security Settings" window will appear. Here you need to change the Owner of the key.
Click the Change link next to the "Owner:" label
![](https://i.imgur.com/2WMYfnH.png)

5. The Select User or Group window will appear.
![](https://i.imgur.com/aFyF7ck.png)

6. On the blank text box type your username. And press the "Check Names" button. If the username was typed in correctly it should fill in the desktop name for you. Now press "OK"

7. Check that the owner has been changed and close the window by pressing "OK". Now we have to give "full control" to the file. Click on the "Edit" button on the Security tab.
![](https://i.imgur.com/IrF2kak.png)

8. On the new window find the User that you added on the previous steps. And after highlighting it select the 'Full Control' check box under 'Allow'. Now press "OK" to apply the changes.
![](https://i.imgur.com/1h1xU8O.png)

Now you have taken ownership and granted full control to the file. Repeat previous steps for all 3 files.
 
 A reboot may be required.
 http://www.syssel.net/hoefs/software_uxtheme.php?lang=en
 
