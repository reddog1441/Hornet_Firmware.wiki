When installing visual micro you may need to copy it into the VS extension folder, (appdata)
http://dev.ardupilot.com/wiki/building-the-code/building-ardupilot-apm-with-visual-studio-visual-micro/

This fixes almost all problems
ad in security, copy visual micro to extention fodler for vs
add exeption to security path for extention,extention/vm,extention/vm/vm for ardu

## Adding a external library
All required libreys for the project are stored in the Needed Lib folder. TO add these to the project you must go Project->Add/import arduino librey->Install new from zip and selece the library
then go Project->Add/import arduino librey->refresh toolchain
then do Project->Add/import arduino librey->User-><YOur library>

external librey must be in ino??