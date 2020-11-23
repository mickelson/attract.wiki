    e.g. zsnes:
    if folder-name and romfilename are identical (C:\attract\EMU\zsnes\roms\mygame1234\mygame1234.smc):

    executable           C:\attract\EMU\zsnes\zsnesw.exe
    args                 -m "[romfilename]\[name].smc"
    rompath              C:\attract\EMU\zsnes\roms\
    romext               <DIR>;smc

    <DIR> just looks at folder names when generating romlist
    set as rom-extension <DIR> (smc is not needed in romext if there are no smc files in root rom folder)
    and set as argument for zsnes -m "[romfilename]\[name].smc"

    just adjust config to appropriate arguments.
also emulators like retroarch support multiple rom files by creating m3u lists
args                 -m "[romfilename]\[name].m3u"
In this system, you can use many types of files like zip, iso, smc all under the same wheel/emulator. 
m3u is just a text file with a list of the roms that are used for any one game (all in the same folder)
you will need one m3u for each game in the same folder. switching roms is done in the emulator interface.

One other thing that works for multiple rom types (in folders) under one wheel is to set up multiple emulators and then use "generate rom list" to combine them into one for a display. Both ways take some setting up.

also, a tip to note here is that [romfilename] and [rompath] add an extra / to the end which can mess up any  build. most of the time the /\ effective command line cancels itself out, but some emu's apparently don't like that. Use a relative path like: 
args                 -m "..\roms\snes\[name]\[name].m3u"

