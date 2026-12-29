# Al Tajhiz sample website

This is a sample of the Al Tajhiz website, in English and Arabic. The drawings and the logo are samples too, and they'll be replaced later. Origin, size and price are blank until we have the real ones.

## Run it on a Mac

1. On this page, click the green **Code** button, then **Download ZIP**.
2. Open your Downloads folder and double-click the ZIP (Safari may have unzipped it already). You'll get a folder called `volcano-roastery-main`.
3. Open Terminal (press Cmd + Space, type "Terminal", press Enter).
4. Paste these two lines and press Enter:

   ```
   cd ~/Downloads/volcano-roastery-main
   python3 -m http.server 8000
   ```

5. Open http://localhost:8000 in your browser and scroll down.

If your Mac asks to install the command line developer tools, click Install, wait for it to finish, then do step 4 again.

Leave Terminal open while you look at the site. When you're done, press Ctrl + C there to stop it.

## Good to know

- Double-clicking `index.html` opens the page, but the scrolling animation won't play. Use the steps above to see it.
- The عربي button at the top right switches to Arabic. You can also open http://localhost:8000/#ar.
- If Terminal says "Address already in use", change 8000 to 8001 in both the command and the web address.
- After you change a file, refresh the page to see it.
