## Installing XAMPP

* Go to [XAMPP for Windows](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows) website. Choose the newest version (usually the top-most), for example `8.2.12` in the image below.

![image](https://github.com/user-attachments/assets/539edb71-d896-415d-97ba-5ebf7a9479e6)

* Download the `xampp-windows-x64-X.X.XX-0-VS16-installer.exe` (like the highlighted file).

![image](https://github.com/user-attachments/assets/2e33aea8-0ab3-4b5d-8311-0a00ec625b50)

* Open the downloaded executable file and click `Next`.

![image](https://github.com/user-attachments/assets/0509d42c-8254-44d5-963b-1d1670daf123)

* Only check MySQL and phpMyAdmin (Apache and PHP cannot be unchecked), and uncheck everything else.

![image](https://github.com/user-attachments/assets/ec58fe30-f615-496d-8b05-a47fa9b88e1b)

* Choose the default folder (`C:\xampp`) and wait for the installation to complete. If there's a popup requiring you to allow access to the firewall, you need to allow it.

![image](https://github.com/user-attachments/assets/7cd74635-31ae-40fc-8cbe-f4266377d74a)

## Downloading the source code

### Cloning from git

`git` is required. Make sure `C:\xampp\htdocs` is deleted before cloning.

```sh
git clone https://github.com/Serena1432/NobihazaVietnamCollection.git C:\xampp\htdocs
```

### Downloading the latest `.zip` file

External file extraction software (WinRAR or 7-Zip) is recommended. Extracting using the integrated file extractor can cause some errors.

* [Download the `.zip` file here](https://github.com/Serena1432/NobihazaVietnamCollection/archive/refs/heads/main.zip).

* Extract the downloaded `.zip` file and you will get a folder called `NobihazaVietnamCollection-main`. Copy all files inside that folder to `C:\xampp\htdocs`.

![image](https://github.com/user-attachments/assets/91f48b73-2eba-4b11-85bf-743c66c851cb)

## Starting XAMPP

* Open the **XAMPP Control Panel** from the Start Menu or `C:\xampp\xampp-control.exe`.

![image](https://github.com/user-attachments/assets/2ed4f736-60ac-4227-804f-807ddc7ee9b7)

* Wait for the Control Panel to start, and start both Apache and MySQL.

![image](https://github.com/user-attachments/assets/1be5c44b-2330-405a-851c-4d0f4b6a71a0)

## Configuration

After the installation is done, head to the [Configuration](Configuration) page.