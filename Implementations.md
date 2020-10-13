# Implementations

## BHoM implementation

In BHoM, You can save your BHoM model \(“save a Revision” of your model\). The Revision can be stored in any of the supported adapters/formats. You can then recover multiple revisions and do a diffing: the differences are stored in a “diff” object.

![](https://user-images.githubusercontent.com/6352844/89522516-4395fe80-d7d9-11ea-829f-99dc141994e5.png)

Once the diffing is done, the “diff” object is enclosed in a Delta for transfer. As previously seen, the Delta simply wraps the Diff adding authoring and security info. The Delta can then be transferred to any AECDeltas-compliant server/service.

![image](https://user-images.githubusercontent.com/6352844/89522662-7e983200-d7d9-11ea-87f0-d520464079df.png)

## 3DRepo

The AECDeltas compliance is enabled by the BHoM-3DRepo connection done through the 3DRepo\_Toolkit. For more, see [https://github.com/BHoM/3DRepo\_Toolkit](https://github.com/BHoM/3DRepo_Toolkit).

![](https://user-images.githubusercontent.com/6352844/89523072-2e6d9f80-d7da-11ea-988e-771f74ccf8ab.png)

## Speckle

Ad-hoc endopoints were developed in the Speckle Server in order to make it AEC-Deltas compliant. These are:

* `StreamGetDelta` which generates a diffing schema matching the AEC Delta specifications.
* `StreamApplyDelta` that enables the application of a delta onto an existing Speckle Stream.

![image](https://user-images.githubusercontent.com/6352844/95865182-49bad500-0d5e-11eb-948c-cfe9fcfb9db8.png)

![image](https://user-images.githubusercontent.com/6352844/95865078-255ef880-0d5e-11eb-9524-2fe68740d163.png)



![](../.gitbook/assets/image%20%28163%29.png)

Documentation: [https://speckle.systems/docs/developers/aec-delta](https://speckle.systems/docs/developers/aec-delta)

