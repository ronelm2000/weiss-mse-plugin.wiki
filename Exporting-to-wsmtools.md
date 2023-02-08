This section assumes you know about the other project, wsmtools, which is responsible for importing/exporting sets and deck lists to various destinations.

## Exporting Your Set
1. Click on the "Export" Button next to the "Save" button. 

   ![image](https://user-images.githubusercontent.com/12634987/217562338-2cf56ae3-71f5-42bc-86cf-af2dbf264ac1.png)
2. Click on HTML to open "Export to HTML" dialog.
3. Put any information as necessary.
4. Save as `.ws-set`. If you also exported images, those will be included in a separate directory.

   ![image](https://user-images.githubusercontent.com/12634987/217562763-df8bfb85-4789-4a84-9b5a-009d8401813f.png)
   ![image](https://user-images.githubusercontent.com/12634987/217562853-3ee48157-2e53-496e-be9b-c3556755ad6c.png)
5. In your wsmtools directory, open Terminal/PowerShell and parse it using the command:
   ```ps
   ./wstools parse /path/to/your.ws-set
   ```
6. In your `Images` sub-directory, put all the images found in `your-files` subdirectory where your `.ws-set` directory was saved.

## Building Your Deck
_(Currently WIP since there's no deck builder GUI yet.)_
1. Create a json file with your deck ratios; a sample is provided [here](https://github.com/ronelm2000/weiss-mse-plugin/releases/download/v2.1.0/deck_test_shamimomo.json).
3. This assumes you know how `wsmtools` work. If not, you can follow the instructions from [here](https://github.com/ronelm2000/wsmtools/blob/master/readme.md) to install ShareX and open TTS on Single Player.
4. Use this command to export the decklist to TTS:
   ```ps
   ./wstools export /path/to/your_deck.json --with sendtcp,upscaling --out sharex
   ```
5. If no errors have occurred, you can proceed to put in the uploaded image link and a sleeves image link of your choice.
   ![image](https://user-images.githubusercontent.com/12634987/217570120-3635eee1-5a01-47b1-a5f3-b84b38431d77.png)

