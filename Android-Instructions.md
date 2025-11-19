These instructions are still WIP but as of now, they work, you will be able to run tele-notify on your android machine (properly your phone or tablet):

to run tele-notify you will need a terminal emulator, on android the go to is Termux and just like with a desktop OS, you will also need to install all the dependencies that the script needs and rely on.
### prerequisites
* Termux (get it from [F-Droid](https://f-droid.org/en/packages/com.termux/) or [Google Play](https://play.google.com/store/apps/details?id=com.termux) or [GitHub](https://github.com/termux/termux-app/releases/latest))
* an internet connection obviously

### steps
1. (optional) if you did not install the Google Play version, then you may 1st want to setup or choose a repo for Termux to improve the download speed, I personally selected the Cloudflare cached repo:
    ```
    termux-change-repo
    ```
2. update installed packages:
    ```
    pkg upgrade
    ```
3. give Termux file system access:
    ```
    termux-setup-storage
    ```
4. install all the necessary packages and libraries:
    ```
    pkg install tesseract python python-pip rust libxslt python-scipy matplotlib && pip install pytesseract Telethon cryptg tenacity beautifulsoup4 lxml meson-python requests
    ```
5. download tesseract arabic data file `ara.traineddata` and put it in the right place:
    ```
    curl -L -o /data/data/com.termux/files/usr/share/tessdata/ara.traineddata \
    https://raw.githubusercontent.com/tesseract-ocr/tessdata/main/ara.traineddata
    ```