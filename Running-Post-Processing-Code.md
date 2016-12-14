Once you have scored and exported your events from REMLogic, you are ready to run the post-processing code to score PLM series and derive various necessary statistics. The program is input-window based and this page will explain the options on each window. To begin scoring, run the MATLAB script `score_plm`.

##Select input event files

![](https://i.imgbox.com/t0AqVaGV.png)

The first window to appear prompts the user to select one or more event files that have been exported from REMLogic to score. The input window defaults to the sample events included with the program, but you can navigate to anywhere in you filesystem to find the desired files. You may select one or multiple files and the program will process all of them.

##Sleep Stage event names

![](https://i.imgbox.com/3o2OHXoI.png)

Enter the names of sleep stages, as they appear in the REMLogic event text file. N4 sleep stage is not expected, but remains as an artifact of certain test sets. The names that appear on first run of the program are the defaults provided by REMLogic, but you may change them if your data has different stage names and your changes will be saved.

##Column Identifiers of Necessary Variables

![](https://i.imgbox.com/BANKiba7.png)

The next window asks for the location of the four necessary variables from the REMLogic event file: *Time*, *Event*, *Duration* and *Location*. You may have exported *Position* or *Sleep Stage* variables as well, but as these are not necessary for the program we really don't care where they are! The program will save your choices for each run

##Arousal/Respiratory event names

![](https://i.imgbox.com/9j3eAaxF.png)

Here, the user should input all of the event names of events they wish to consider as Arousal or Respiratory events. This can be copy-and-pasted from the REMLogic exported event file header, or entered manually. These settings will also be saved.

##LMA and channel names

![](https://i.imgbox.com/27f9pUSN.png)

LMA are events you wish to score as leg movements. Depending on your REMLogic settings, there may be multiple event types you wish to consider. Likewise, the Leg Channel names should be selected from those available in the event text file. You may specify several possible channel names for each leg if, for instance, the files you wish to score have a mix of channel names (hopefully they are consistent, but we have run into datasets when testing that have nonuniform channel names). Settings will be saved. During scoring, left/right classification of leg movements will be determined based on the channel on which the LMA is scored - **not** the names of the events (i.e. a *left_LM* event on the right leg channel will be considered a right leg LM). Bilateral scoring will be handled by the programming.

##PLM scoring parameters

![](https://i.imgbox.com/OyOfgXlG.png)

These are the recommended settings for scoring PLM, as per the WASM 2016 scoring standards. These may be changed for research purposes, but the settings will *not* be saved in order to preserve the recommended parameters. You may uncheck the boxes for Arousal and Respiratory events if you wish to ignore these during scoring.
