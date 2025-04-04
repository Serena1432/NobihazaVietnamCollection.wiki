## Installing XAMPP

* Go to the [XAMPP for Linux](https://sourceforge.net/projects/xampp/files/XAMPP%20Linux) website. Choose the newest version (usually the top-most), for example `8.2.12` in the image below.

![image](https://github.com/user-attachments/assets/55963a28-6811-4a3b-b3cc-884f8af09d57)

* Download the `xampp-linux-x64-X.X.XX-0-installer.run` file.

![image](https://github.com/user-attachments/assets/49ba9341-e700-4553-ac70-23ffd6508534)

* `chmod` the executable file to make sure the file is executable:

```sh
chmod +x xampp-linux-x64-X.X.XX-0-installer.run    # Replace X.X.XX with your downloaded version
```

* Run the executable file. Root access is required.

If you're running on Wayland the GUI installer may not be shown as the image below, but you can still use the command-line installer to install the application:

![image](https://github.com/user-attachments/assets/8f735d3f-73f0-4186-9c9d-4cdf90505871)

* Check the `XAMPP Core Files` option (or press `y` if using the command-line installer) and uncheck `XAMPP Developer Files` (or press `n`):

![image](https://github.com/user-attachments/assets/354a6ffc-5157-4ecb-a9d2-2c8be19e2b16)

* Confirm that the application will be installed to `/opt/lampp`, and then wait for the installation.

![image](https://github.com/user-attachments/assets/a59c559c-fd97-4ec4-a4ca-9211e9a49d87)

## Downloading the source code

You can download the source code either by cloning the repository or download the latest `.zip` file:

### Clone the repository

`git` is required. Make sure `/opt/lampp/htdocs` is deleted before cloning.

```sh
# Clone the source code. Root access may be required.
git clone https://github.com/Serena1432/NobihazaVietnamCollection.git /opt/lampp/htdocs
# Make htdocs writeable by the user account
chmod -R 755 /opt/lampp/htdocs
```

### Download the latest `.zip` file

```sh
# Download the latest source code as .zip
curl -L -o nbhz.zip https://github.com/Serena1432/NobihazaVietnamCollection/archive/refs/heads/main.zip
# Extract to /opt/lampp/htdocs. Root access may be required.
unzip nbhz.zip -d /opt/lampp/htdocs
# Move the subdirectory to the main `htdocs` directory
mv /opt/lampp/htdocs/NobihazaVietnamCollection-main/* /opt/lampp/htdocs
# Make htdocs writeable by the user account
chmod -R 755 /opt/lampp/htdocs
```

## Starting XAMPP

Root access is required.

```sh
/opt/lampp/xampp start
```

## Configuration

After the installation is done, head to the [Configuration](Configuration) page.