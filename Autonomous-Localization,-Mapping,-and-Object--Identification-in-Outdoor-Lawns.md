# Abstract

The deployment of mobile robots in household applications has seen an aggressive expansion in recent years. Although these robots are growing in popularity, their functionality in  terms of navigational intelligence has lagged corresponding
academic research. This is particularly true for outdoor settings where a multitude of challenges complicates direct translation of indoor technology. This project focuses on the development of key technology enablers for the outdoor deployment of an
autonomous mobile robot platform within the use case of lawn mowing.

<br>
<p align="center">
<img alt="Semantic Segmentation Pipeline" src="https://user-images.githubusercontent.com/60353781/174913775-658b7a4e-12d3-4ad5-a95b-71e90d8c9a42.png"  style="width:100%">
</a>
<br>
<figcaption align = "center"><b>Cell Classification Pipeline</b></figcaption>
</p>

One objective of project is to implement computer vision methods that successfully determine traversable areas and aid in navigating the environment while avoiding obstacles. This approach involved pixel mapping the terrain to ensure the autonomous lawn mower remained on the grass and did not stray onto a sidewalk or run into people or objects on the lawn. Since our task required producing an accurate prediction of the semantic class that a pixel belonged to, we chose semantic segmentation as an analogous high-level vision problem. However, rather than segmenting the background and foreground, we use a multi-class semantic segmentation approach. 
To train our model , we used the SGD optimizer with a learning rate of 0.1, batch size of 16 and a poly learning rate of power 0.9. We trained our model for 50 epochs using cross entropy loss (Here, an epoch is defined as a complete pass over the training set). After every 5 steps we measured the mIoU and pixel accuracy using the validation set. Our code using Mobilenetv2 and Deeplabv3+ converges to approximately 78.9% mIoU on the Freiburg dataset.  

# Funding
**Autonomous Localization, Mapping, and Object Identification in Outdoor Lawns**
<br> 
PIs: Matthias Schmid, Co-PIs: **Jerome McClendon**, Venkat Krovi, Yunyi Jia, Bing Li
<br>
_Samsung Electronics America, Inc and Department of Commerce, South Carolina_
<br>
$292,285 (2019)

