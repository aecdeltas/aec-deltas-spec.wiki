# Tools and example application

## BHoM, 3DRepo, Speckle

![](https://user-images.githubusercontent.com/6352844/89519957-17787e80-d7d5-11ea-8cf7-24bbb7308454.png)

## BHoM

Text to describe bhom

![](https://user-images.githubusercontent.com/6352844/89520028-2eb76c00-d7d5-11ea-95a2-480c618b2982.png)





![](https://user-images.githubusercontent.com/6352844/89520050-3545e380-d7d5-11ea-8294-5eb8eacf107f.png)





![](https://user-images.githubusercontent.com/6352844/89520289-8bb32200-d7d5-11ea-9ee2-13cf4d388009.png)



![](https://user-images.githubusercontent.com/6352844/89520412-b8673980-d7d5-11ea-95a6-f3edd06beda6.png)



![](https://user-images.githubusercontent.com/6352844/89520434-c1f0a180-d7d5-11ea-9f37-7d9574f12d92.png)

## 3DRepo

3D Repo is a Software-as-a-Service (SaaS) platform for Building Information Modelling (BIM) coordination. Through 3D Repo, multidisciplinary teams can communicate and access live BIM data through a web browser. It is a multi-award-winning, easy to use, encrypted digital platform for BIM data.

3D Repo is transforming how construction projects are designed and delivered by democratising data, mitigating risk and reducing complexity for architects, engineers and contractors. 

It has already helped clients track progress and make informed decisions to deliver projects on time, manage health and safety and project risks, and achieve over 20% improvement in project coordination and efficiency.

Through the BHoM integration, 3DRepo allows to:

* Display models on the 3DRepo platform
* Share BHoM models and entire projects
* Save multiple versions and compare/restore them
* Perform diffing in 3DRepo-Query, filter and group models also using their BHoM properties

## Speckle

Text to introduce speckle

![](../.gitbook/assets/image%20%28159%29.png)

Further text to explain speckle



![](../.gitbook/assets/image%20%28157%29.png)

Through the BHoM integration, Speckle nicely complements BHoM as it allows to:

* Display BHoM models on the Web for free-Deploy speckle server to host NDA-binded projects
* Rapidly share BHoM models between speckle clients \(e.g. between different machines/host software\)
* Save multiple versions and compare/restore them
* Query, filter and group models also using their BHoM properties

## AECDeltas integration

As we've seen, the BHoM allows to import and export between any platform supported by it. In order to enable AECDeltas, adapters were developed between BHoM and Speckle and BHoM and 3DRepo. 

This enabled full interoperability within the tools involved in AECDeltas.   
In the following example, a model in defined in Revit and exported to 3DRepo and/or Speckle in 3 simple steps:

1. The model is opened in Revit.  
2. The model is imported \(“Pulled”\) from Revit and converted into the BHoM format.  
 This is done in via Rhino-Grasshopper, but could be done in Dynamo or Excel.  
3. The model is exported from BHoM to 3DRepo \(“Pushed”\) and/or Speckle. 

![](https://user-images.githubusercontent.com/6352844/89520628-0b40f100-d7d6-11ea-8bdc-a1bb032ae6b7.png)

## Reference implementation - example video

