# Install
1. Install the Arduino IDE
1. Download and install visual micro
2. Copy the install directory (by default C:\Program Files (x86)\Visual Micro) to the visual studio extension folder (by default C:\Users\USER\AppData\Local\Microsoft\VisualStudio\12.0\Extensions)
3. Add permission to the extension (TOOLS->Options->Environment->Add-in Security)
NOTE: 
Usually you only need to add the install directory to the permission to list(C:\Program Files (x86)\Visual Micro) but sometimes visual studio dose not like this. If this dose not work add the following directories
C:\Users\USER\AppData\Local\Microsoft\VisualStudio\12.0\Extensions
C:\Users\USER\AppData\Local\Microsoft\VisualStudio\12.0\Extensions\Visual Micro
C:\Users\USER\AppData\Local\Microsoft\VisualStudio\12.0\Extensions\Visual Micro\Visual Micro for Arduino
One of these fixes the problem.

# Setup
After you have installed visual micro you should get a setup window when you first start visual studio again(if you don't it means the install probably didn't work, see above). In this window set the version to Arduino 1.6 and enter the Arduino IDE location, leave the other 2 spaces blank.

# Recommended config
## Debug build
For some reason by default visual micro will put a break point in for you whenever you run the project. To disable this go TOOLS->Visual Micro->Tutorial mode
## INO file
By default visual studio dose not recognize INO files as c files and wont give you access to any of the feature (coloring, auto correct) usually presented for cpp files. To fix this go (TOOLS->Options->Text Editor->File extensions) and enter ino in the extension box and set the editor to c++ and hit add (this may take a restart to show)