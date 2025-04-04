## Installing XAMPP

* Go to [XAMPP for macOS](https://sourceforge.net/projects/xampp/files/XAMPP%20Mac%20OS%20X) website. Choose the newest version (usually the top-most), for example `8.2.4` in the image below.

![image](https://github.com/user-attachments/assets/bce0ada6-d2c0-4468-b4a5-37306888f557)

* Download the `xampp-osx-X.X.X-0-installer.dmg` file.

![image](https://github.com/user-attachments/assets/49f83a8f-ff16-4ed6-b408-56641733f675)

* Open the `.dmg` file and double-click the `xampp-osx-X.X.X-0-installer.app` file.

![image](https://github.com/user-attachments/assets/fc5aceb6-9e46-4850-8c03-de7ad3f95493)

* Type your macOS password and wait for the GUI installer to start. Press `Next`.

![image](https://github.com/user-attachments/assets/b086e4d2-cf8b-4b8f-97b0-df1ac1550148)

* Check `XAMPP Core Files` and uncheck `XAMPP Developer Files`.

![image](https://github.com/user-attachments/assets/483d85c5-8d60-462f-978b-d233ca053b04)

* Confirm that XAMPP will be installed to `/Applications/XAMPP`, and wait for the installation to complete.

![image](https://github.com/user-attachments/assets/bc2e7402-d9f4-4370-a7ff-97576b63526d)

## Downloading the source code

### Cloning from git

`git` is required. Make sure `/Applications/XAMPP/xamppfiles/htdocs` is deleted before cloning.

```sh
# Clone the source code. Root access may be required.
git clone https://github.com/Serena1432/NobihazaVietnamCollection.git /Applications/XAMPP/xamppfiles/htdocs
# Make htdocs writeable by the user account
chmod -R 755 /Applications/XAMPP/xamppfiles/htdocs
```

### Downloading the latest `.zip` file

* [Download the `.zip` file here](https://github.com/Serena1432/NobihazaVietnamCollection/archive/refs/heads/main.zip).

* Extract the downloaded `.zip` file and you will get a folder called `NobihazaVietnamCollection-main`. Copy all files inside that folder to `/Applications/XAMPP/xamppfiles/htdocs`.

![image](https://github.com/user-attachments/assets/790e4e8e-3428-4bcf-9b28-ba27017829c9)

* Make `htdocs` writable by the user account:

```sh
chmod -R 755 /Applications/XAMPP/xamppfiles/htdocs
```

## Starting XAMPP

* Open `manager-osx` from Launchpad, or from `/Applications/XAMPP`.

![image](https://github.com/user-attachments/assets/d2869a76-4c32-438f-8b64-452bcd1f484b)

* Type your macOS password and wait for the manager to start. Go to the `Manage Servers` tab and start `Apache Web Server` and `MySQL Database`.

![image](https://github.com/user-attachments/assets/3ddb8551-9a9b-4e7a-8f83-120787cd160b)

## Configuration

After the installation is done, head to the [Configuration](Configuration) page.