This page is for the owner. Merging into `main` here sends nothing to the players: a new jar reaches them through the pack.

1. Merge the pull request when the check is green and you have reviewed the change. Look especially carefully at network requests, work with files, and changes in `libs.txt` and `build.py`.
2. Update the code and build:

   ```
   git pull
   python build.py
   ```

3. Close the game and put `dist/2P2Rcompat-1.0.0.jar` into the instance you play in. Play and look through the log.
4. If the change isn't client-only, update the jar on the server and restart it.
5. Send it to the players with the publishing script: 2P2Rcompat will be in its list of changes.
