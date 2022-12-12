# Data formats

Motive exports reconstructed 3D tracking data in various file formats and exported files can be imported into other pipelines to further utilize capture data. Available export formats include `CSV`, `C3D`, `FBX`, `BVH`, and `TRC`. Depending on which options are enabled, exported data may include reconstructed marker data, 6 Degree of Freedom (6 DoF) rigid body data, or skeleton data. The following chart shows what data types are available in different export formats:

|  Tracking Data Type   |CSV  |C3D  |FBX |  BVH | TRC |
|-|-|-|-|-|-|
|Reconstructed 3D Marker Data|• |•|•| |•|
|6 Degree of Freedom Rigid Body Data|• | |•| | |
|Skeleton Data|• | |•|• | |


# Exporting 

1. Select the take you want to export in the `Data` pane

<img width="346" alt="image" src="https://user-images.githubusercontent.com/51993947/207164465-84ed7bb5-aa6d-44bf-b0a9-746733233ecc.png">


2. Go to File > Export motion data

3. Select your `Data format` (`CSV`, `C3D`, `FBX`, `BVH`, and `TRC`)and amend the `Export settings` (depending on how the file will be used later)

<img width="556" alt="image" src="https://user-images.githubusercontent.com/51993947/207164932-64e46412-a774-445b-b1eb-f3ded13986a7.png">


4. Export