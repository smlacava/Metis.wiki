# <span style="color:blue"></span>
<p align="center">
  <img src="https://github.com/smlacava/Metis/blob/main/Images/owl_logo.png" width="200" title="hover text">
</p>

#

The **similarity scores** are values that represent the similarity between two samples, either related to the same subjects (**genuine scores**) or to different subjects (**impostor scores**).

**METIS** estimates those similarity scores (ss), eventually separating genuine and impostor scores, through the following formula:

<p align="center">
  <a href="https://www.codecogs.com/eqnedit.php?latex=\frac{1}{d+1}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{1}{d+1}" title="\frac{1}{d+1}" /></a>
</p>

Where d is the distance between two samples, computed between the corresponding feature vectors.



There are various distance metrics which can be used, described in the related [section of this wiki](https://github.com/smlacava/Metis/wiki/Distances).