> **Note:** these instructions are for the retired Python bot (v3, now in `legacy/`). The Nim bot (v4) hasn't been tried on Android; it needs TDLib built for it.

A Telethon client that needs to listen 24/7 should be deployed to a server, so unless you have a compelling argument to justify running this on your android phone or tablet, you should deploy it to a server, anyway let's begin:

To run tele-notify you will need a terminal emulator, on android the go to is Termux and just like with a desktop OS, you will also need to install all the dependencies that the script needs and relies on.
### prerequisites
* Termux (get it from [F-Droid](https://f-droid.org/en/packages/com.termux/) or [Google Play](https://play.google.com/store/apps/details?id=com.termux) or [GitHub](https://github.com/termux/termux-app/releases/latest))
* an internet connection obviously
* [FakeStandby](https://github.com/JonasBernard/FakeStandby) to turn off the screen without switching the device into standby which may kill Termux, this is highly recommended in certain scenarios.

### steps
1. (optional) if you did not install the Google Play version, then you may 1st want to set up or choose a repo for Termux to improve the download speed, I personally selected the Cloudflare cached repo:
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
    pkg install git tesseract python python-pip rust libxslt python-scipy matplotlib && pip install pytesseract Telethon cryptg tenacity beautifulsoup4 lxml meson-python requests Cython && MATHLIB=m LDFLAGS="-lpython3.12" pip3 install --no-build-isolation --no-cache-dir scikit_learn
    ```
5. download tesseract Arabic data file `ara.traineddata` and put it in the right place:
    ```
    curl -L -o /data/data/com.termux/files/usr/share/tessdata/ara.traineddata \
    https://raw.githubusercontent.com/tesseract-ocr/tessdata/main/ara.traineddata
    ```
6. clone the repo and `cd` to the repo's folder:
    ```
    git clone https://github.com/5wHN28Dg/tele-notify.git storage/downloads/tele-notify && cd storage/downloads/tele-notify
    ```
7. open `cofig.json` or `config_simple.json` and fill in the required info.
8. run `main.py` or `main_simple.py` and enjoy:
    ```
    python3 main.py
    ```
9. (optional) if you intend to leave the script running even when you're not actively using your device, then it might be wise to use FakeStandby.