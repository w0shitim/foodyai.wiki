 **Images could be resized and saved as a file by following block of code:**

from PIL import Image
import os, sys

path = "img/"
dirs = os.listdir( path )

def resize():
    for item in dirs:
        if os.path.isfile(path+item):
            im = Image.open(path+item)
            f, e = os.path.splitext(path+item)
            imResize = im.resize((400,400), Image.Resampling.LANCZOS)
            imResize.save(f + ' resized.jpg', 'JPEG', quality=90)
        
resize()



