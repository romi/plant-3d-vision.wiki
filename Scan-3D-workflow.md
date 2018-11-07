This wiki describes the workflow used is Scan3D.

# Available reconstruction algorithms:
We here describe the reconstruction algorithms available:
* `ROI_mask`: compute masks defining the pixels related to the observed plant;
* `space carving`: ;
* `skeleton`: ;
* `spanning_tree`: ;
* `colmaps`: ;

# Global workflow:
We here fully describe the workflow, especially what may be hidden to the user.

## Folder organisation:
Each image of the biological dataset is named `img_###.ext`, where `###` is a number corresponding to their order of acquisition and `ext` the image file format.
Each **biological dataset** is saved in a separate folder named `dataset_YYYY-MM-DD_hh:mm:ss`.
The **raw images** are all saved under an `images` folder.
All intermediary images, such as masks, are saved under a separate folder named `mask`.

_Example_:
```
dataset_2018-11-07_16:10:30
|-images: img_000.jpg, img_001.jpg, ...
|-space_carving:
|-masks:
|-colmaps:
```

## OMERO database organisation:
We here describe how the "folder organisation" is mapped to the OMERO database.