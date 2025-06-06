### Table of contents
1. [Set-up Node.js](#set-up-node.js)
2. [Download Git](#download-git)
3. [Download VScode](#download-vscode)
4. [Download Ionic Module](#download-ionic-module)
5. [Set-up Project Repository](#set-up-project-repisotory)
6. [Creating Your First Commit](#creating-your-first-commit)

## Set-up Node.js
1. Go to this website [Node.js - Download](https://nodejs.org/en/download)
2. Click **Windows Installer (.msi)** button to start downloading
3. After downloading **node-vXX-XX.X-x64**, double click to start the installation and set-up of Node.js
4. Restart your unit after the installation and set-up
5. To verify the if node is downloaded properly done:
   * Open your **Command Prompt**
   * Type `npm--version`
   * It should print the version e.g **10.9.2**

## Download Git
1. Go to this website [Git - Download](https://git-scm.com/downloads/win)
2. Click **Click here to download** button to start downloading
3. After downloading **Git-X.XX.X-64-bit.exe**, double click to start the installation and set-up of Git
4. Restart your unit after the installation and set-up
5. To verify the if Git is downloaded properly done:
   * Open your **Command Prompt**
   * Type `git --version`
   * It should print the version e.g **git version 2.49.0.windows.1**

## Download VScode
1. Go to this website [VScode- Download](https://code.visualstudio.com/)
2. Click **Download for Windows** button to start downloading
3. After downloading **VSCodeUserSetup-x64-X.XXX.X.exe**, double click to start the installation and set-up of VScode

## Download Ionic Module
1. Open **Command Prompt**
2. Type `npm i -g @ionic/cli` to download the Ionic module
3. After download, you can verify it by typing `ionic --version`. It should print the Ionic version e.g. **7.2.1**
4. Type `npm install @angular/cli --global` then enter to start downloading additional module for our project.


## Set-up Project Repository
1. Create project folder e.g. **C:\Users\{user}\Projects**
2. Open **Command Prompt** then go to your project directory by typing `cd` command e.g. `cd C:\Users\{user}\Projects` then enter
3. Type `git clone https://github.com/LakbayPh/brgy-service.git` then enter to start copying our git repository
   * <img width="520" alt="image" src="https://github.com/user-attachments/assets/ac7c4d6a-f6f2-4759-85d8-68e2ed7e753d" />
4. Type `code ...` then enter, to open your VScode IDE. You should be able to see our project in your unit.
5. Type `cd brgy-service` then enter to redirect to our project file.
6. To check if the project was successfully copied to your local machine. type `ionic serve` then enter
   * <img width="851" alt="image" src="https://github.com/user-attachments/assets/a92af449-4b36-4d1e-b698-c78edd0379d7" />
   * Web browser will open, and you should be able to check our website in your local machine.

## Creating Your First Commit
1. Open **VScode*
2. In **VScode** click `File> Open Folder..` or you can use shortcut `Ctrl+K > Ctrl+O`
3. Select the project folder `brgy-service` under `C:\Users\{user}\Projects` directory, then click **select folder** button.
4. Under **Git** side menu or `Ctrl + shift + G`, click more actions icons `... > Branch > Create Branch From...`
   * ![image](https://github.com/user-attachments/assets/49586b82-a3e2-4f95-92cc-bedf233996e4)
5. Select the `origin/develop/june` then enter your desired branch name e.g. `develop/june_first_commit`
   * ![image](https://github.com/user-attachments/assets/733c2b33-168b-489d-a507-0164d7dd6aaa)
6. To check if you successfully created your new branch. Go to **Git** side menu or `Ctrl + shift + G`, then beside **SOURCE CONTROL** click more actions `...`
   * Make sure that { Repositories | Changes | Graph } are all checked
   * ![image](https://github.com/user-attachments/assets/84b41419-7603-4c7a-8392-ebbd6b29e330)
   * You should be able to see your branch under **SOURCE CONTROL**
   * <img width="345" alt="image" src="https://github.com/user-attachments/assets/f0aed370-97af-4518-8313-0785e277a510" />
7. Go to **Explorer** side menu or use shortcut `Ctrl + shift + e`, then go to **home.page.html** `src > app > home > home.page.html`
8. Add your new Card using `<ion-card>` inside `<ion-col>` tag. 
   * **Note: Maintain having 2 columns only per row**
>     <ion-card>
>         <ion-card-header>
>             <ion-card-title>
>                 <a href="#Github link">#Name</a>
>             </ion-card-title>
>             <ion-card-subtitle>#Role</ion-card-subtitle>
>         </ion-card-header>
>         <ion-card-content>
>             #Introduction
>         </ion-card-content>
>     </ion-card>
9. Once done, open **Git** side menu or use shortcut `Ctrl + shift + g`
10. Enter commit message [Welcome] #Name, and make sure to stage all your commit by clicking the `+` button beside the **Changes**
    * ![image](https://github.com/user-attachments/assets/f48f15f2-bc5e-48ce-8b7a-fa6150106a34)
11. Click **Commit** button.
12. Click **Sync Changes** button.

### Congrats on your first contribution 🎊

