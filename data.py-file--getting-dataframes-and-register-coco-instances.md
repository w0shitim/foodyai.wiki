data.py file 

In our repository in github, branch Data, you could find a python file in the address foodyai/foodyai/data/datareg.py  
- function get_dataframes return all four dataframes, and
- function blob_coco_register() does things that is needed to start training model like
* creating blob for annotations
* list_blob for images in image folder
* downloading annotations as string
* making coco object by the path
* and register coco instances
I did also download as string for all blobs in list_blob, but I do not know it is needed when we do register coco instances, I have the code and I could add it as well, if in training you encounter the error

