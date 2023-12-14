## Code Storage

You can use sftp or WinSCP to transfer and store your code between your laptops and your trilbots, but the easiest way is to use VS Code and GitHub.

Helpful pages:
 - [Linux Command Line Cheat Sheet](https://cheatography.com/davechild/cheat-sheets/linux-command-line/)
 - [GitHub Cheat Sheet](https://training.github.com/downloads/github-git-cheat-sheet.pdf)

## Github

If you don't already have a [GitHub](https://github.com/) account create one, it is the easiest way to backup and store your code online and to use version control.

Make a fork of the module GitHub repository to store your own code.
1. If you already have the module repository (ROB1002) on your Raspberry Pi please delete it, either using WinSCP or the terminal using ```rm -rf ROB1002``` in the directory where the folder is stored.
2. On the [ROB1002](https://github.com/LCAS/ROB1002) page click on Fork to create a copy of the page and code in your account.

![image](https://github.com/LCAS/ROB1002/assets/6209386/3d0be142-ebbd-4961-8581-832c0804bfa7)

3. Once you have your own fork, click on the green Code button under HTTPS and copy the link, something like this ```https://github.com/<username>/ROB1002.git```.

![image](https://github.com/LCAS/ROB1002/assets/6209386/70a1f8de-915e-4a80-a259-1255ff5a2533)

4. In the terminal connected to the Raspberry Pi via SSH go to the home directory ```cd```.
5. Run ```git clone https://github.com/<username>/ROB1002.git``` this will download the code to your Pi.

## VS Code

If you haven't already installed [VS Code](https://code.visualstudio.com/) install it, it is the easiest way to edit code on your trilobot.

1. Open VS code, in the left bar click on Extensions.
2. Search for "Remote Explorer" and install it.

![image](https://github.com/LCAS/ROB1002/assets/6209386/933220df-db24-4856-99e4-7356e938c2fb)

3. Once installed click on Remote Explorer in the left bar.
4. Next to SSH click the + button, to add a new remote computer.

![image](https://github.com/LCAS/ROB1002/assets/6209386/3714df36-7610-4804-abb6-4c53e088e737)

5. In the box that pops up enter your Pi's username and computer name ```ssh username@computername```.

![image](https://github.com/LCAS/ROB1002/assets/6209386/dcb49f61-5c95-42e0-af34-3b2faabe3a4f)

6. Press enter and enter your password, it may ask a few times.

7. Click on Open Folder.
![image](https://github.com/LCAS/ROB1002/assets/6209386/6bf9e084-215f-478e-aecd-3686eb689330)

8. In the popup window select ```/home/pi```

![image](https://github.com/LCAS/ROB1002/assets/6209386/d426fea1-697e-47a2-b439-94f83bc9179e)

9. If all works as it should, the Explorer pannel on the left the files on your Pi should be shown.

![image](https://github.com/LCAS/ROB1002/assets/6209386/3ea6c5b0-003a-40f7-b1e6-0cd04f013f2a)

## VS Code Upload/Download to GitHub

When you change files in your ROB1002 folder the changes should be shown under the Source Control panel.

It should ask you to login to GitHub.

To commit your changes and upload them to GitHub.
1. Enter a short messages about the changes.
2. Click Commit.
3. Click Push.

To download any changes from GitHub to your Pi, the button should change to Pull or Sync.

![image](https://github.com/LCAS/ROB1002/assets/6209386/2a89937c-8460-441d-9539-55297908c723)