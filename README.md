# Volcano Roastery sample website

This is a sample of the Volcano Roastery website, in English and Arabic. The drawings are samples too, and they'll be replaced later. Origin, size and price are blank until we have the real ones.

To see it, download the files and run the site on your own computer. On this page, click the green **Code** button, then **Download ZIP**, and follow the steps for your computer.

## On a Mac

1. Open your Downloads folder and double-click the ZIP (Safari may have unzipped it already). You'll get a folder called `volcano-roastery-main`.
2. Open Terminal (press Cmd + Space, type "Terminal", press Enter).
3. Paste these two lines and press Enter:

   ```
   cd ~/Downloads/volcano-roastery-main
   python3 -m http.server 8000
   ```

4. Open http://localhost:8000 in your browser and scroll down.

If your Mac asks to install the command line developer tools, click Install, wait for it to finish, then do step 3 again.

## On Windows

1. Install Python from https://www.python.org/downloads/ if you don't have it.
2. Open your Downloads folder, right-click the ZIP and choose **Extract All**.
3. Open the extracted folder until you see `index.html`. There may be a second folder with the same name inside the first.
4. Click the address bar at the top of that window, type `cmd` and press Enter. A black window opens.
5. Paste this line there and press Enter:

   ```
   py -m http.server 8000
   ```

6. Open http://localhost:8000 in your browser and scroll down.

If Windows Firewall asks about Python, you can click Cancel. The site still opens on your own computer.

## Good to know

- Leave the Terminal or black window open while you look at the site. When you're done, press Ctrl + C there to stop it.
- Double-clicking `index.html` opens the page, but the scrolling animation won't play. Use the steps above to see it.
- The عربي button at the top right switches to Arabic. You can also open http://localhost:8000/#ar.
- If you get an error that the address or port is already in use, change 8000 to 8001 in both the command and the web address.
- After you change a file, refresh the page to see it.
