There are triggers you can lift from certain stages (we both used Cold Hard Crash) called a "Trigger_GemPath_In" that will change the bgm when you enter it and another called "Trigger_GemPath_Out" to change it back. Just copy-paste them into your levels where you want the music to change.

I have also found triggers like “Trigger_GemPath_Begin” on the “Sewer or Later” Gem Path which also changes the music, if you see a trigger like this they may also be useful to you depending on the situation. That said the Cold Hard Crash triggers are more likely to be useful for a general use case.
To change the music to not be from Cold Hard Crash, do the following. 

    • Click the "> L218_ColdHardCrash_Music.igz"  while on the GemPath_In selection.

    • use the searchbar on the top left and search "music"

    • look for the tracks under sound_streams/ - wavs/ - Music/

    • the top item should be your default level music, the items below will be tied to gem routes, death routes, bonuses etc. you can tell which is which by the file name i.e. CB2_L202_Bonus or CB2_L202_Gem

    • on the item you want to change the music for select "Import audio" and change to another audio track on your pc. If you want to use another track from NST open that stage, repeat the steps to see it's .snd file and select "Extract audio" first.

    • repeat the last several steps for GemPath_Out and the "CB2_L202" with no Bonus/Gem/Etc. at the end to change the music when you leave. If you want to change the music to the original track, you can export the audio of the default stage music and then import it back here.

    • please, use copyright safe music with this, plenty of youtubers cover custom levels now lets not scare them off


If your interest is specifically in changing your background music for a gem/death/bonus route, you can follow a similar setup but without the triggers. Just open the .pak, search for "music" and check for items with the name "Bonus" or "Gem." You can replace them as you see fit.