# Song-list-to-mp3-converter

**THIS PROGRAM ONLY CONVERTS A SONG LIST TO DOWNLOADED MP3s**

**DOWNLOADING THE PICARD SOFTWARE IS NEEDED FOR THE SONG TAGGING/NAMING (IT'S FREE)**


**HOW IT WORKS:**
All you have to do is put in a list of songs (search queries) in the songs.txt file separated by new lines (you can delete the sample songs in the songs.txt file). All this code does is takes each query from the list and searches it and converts and downloads it as an mp3 file.

**TO RUN:**
1. In the folder in your file explorer right click anywhere and click on "Open in Terminal".
2. Then type `python .\mp3converter.py` and press enter. Let the code run on its own, it will search and download every song on the txt file list as an MP3.
3. To change all the names of the files and add song tags, use the [Picard](https://picard.musicbrainz.org/) app to dump all the downloaded files, scan and save/overwrite the MP3s with their tags and album pictures.
4. Use any MP3 player app to play the songs! Tagging the songs with Picard should edit the files' metadata to include their album, titles and picture so file name doesn't really matter. 

**TIPS:**
- Use [Chosic](https://www.chosic.com/spotify-playlist-exporter) to turn your Spotify playlists to text.
- Use AI to format the list and put the word "topic" after every song so the first video is more likely to be the official video.
- To check if anything's missing, select all the downloaded files in Downloads and right click Copy As Path to copy as text. Then ask AI to compare and see if anything's missing to the Spotify playlist txt file.
- Use [MusicBee](https://getmusicbee.com/downloads/) as the MP3 player and get the [Spotify skins/plugins](https://getmusicbee.com/addons/s/?q=eris&type=all) to get a Spotify-like experience.
