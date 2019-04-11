# Planning on building Dot?

## Step #1
Your going to want to git clone our repo, you can open any shell or cmd prompt and type `git clone https://github.com/EnderAndFireDev/dot-browser`. **Git must be installed on your Machine, and to PATH.**

## Step #2
Open the `dot-browser` folder. Here you should see a few folders, find the `wexond` folder. Now `Shift + Right Click` in the window. Click on `Open command window here` or `Open powershell window here`.

## Step #3
In your shell, type `npm install` to install all the dependencies. This should take around 5 to 30 minutes, based on the type of machine. You will have to re-do this process if you are planning on updating Wexond (Our Browser Engine).

## Step #4
Now you've installed the dependencies, you can run some commands!

| Command     | Description |
| ---      | ---       |
| `npm run dev` | Runs Development mode, most used in this case. |
| `npm run compile-win32`     | Compile Dot for Windows Machines. |
| `npm run compile-darwin`     | Compile Dot for MacOS Machines. |
| `npm run compile-linux`     | Compile Dot for Linux Machines. |
| `npm run start`     | Just starts Electron, development server is not loaded. |