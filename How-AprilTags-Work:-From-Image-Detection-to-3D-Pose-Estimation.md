# Introduction
Computer vision is what allows machines to interpret information from images and videos, but when an object is identified, it does not necessarily reveal its position and orientation in three-dimensional space. AprilTags help in bridging this gap as they serve as an easily recognizable visual marker that computers can use as reference points. Originally developed by Edwin Olson back in 2011, AprilTags are square, black-and-white markers that encode unique identification numbers within binary patterns [1].

<img width="350" height="350" alt="apriltag" src="https://github.com/user-attachments/assets/d43ae3c2-efac-4cf4-af01-1b7694f2f167" />

The traditional QR code is primarily designed to store information. Unlike the traditional QR code, AprilTags are designed for reliable detection and precise localization. By analyzing the boundaries and corners of an AprilTag within a camera image, computer vision algorithms can identify an AprilTag and proceed to determine its location in the image. With the help of known marker dimensions and camera calibration, this information can be used to estimate the marker's 3D position and orientation (also known as its six-degree-of-freedom pose). 

With these capabilities, AprilTags are useful in applications spanning from robot localization, augmented reality (AR), and camera calibration. This article will be exploring the structure of AprilTags, the algorithms used to detect and identify them, and the math behind converting a 2D image coordinate to 3D pose estimations. This article will also discuss practical implementation techniques and the limitations of AprilTag-based computer vision systems. 

# Background: Understanding AprilTags
AprilTags can be categorized as fiducial markers, which means that they are artificial reference points that are designed to be easily recognized by computer vision systems. Fiducial markers have predefined patterns and dimensions that allow for more consistent identification. Traditionally, an AprilTag consists of a square grid of both black and white cells surrounded by a contrasting border. The border is meant to help the detection algorithm locate the marker, while the interior grid cells encode a unique identification number [1].

## AprilTag Families and Encoding
AprilTags are organized into various tag families, each of whcih defines a collection of unique binary patterns. For example, if we take a look at the tag36h11 family, we can see this family uses 36 data bits and has a minimum Hamming distance of 11 between valid tag codes. Hamming distance describes the number of bits that differ between two binary sequences. A sufficiently large Hamming distance is important so that AprilTag detection can tolerate some incorrectly detected bits while also reducing the likelihood of confusing one marker with another [1].

Different families of tags have trade-offs between the number of available markers, marker size, and detection reliability. The appropriate family truly just depends on the requirements of the application [4]. 

## Evolution of AprilTags
Since their first introduction in 2011, AprilTags have undergone numerous improvements. Introduced in 2016, AprilTag 2 was introduced as a redesign of the detection algorithm to improve computational efficiency and detection reliability while simultaneosuly retaining the original encoding scheme [2]. Later on, AprilTag 3 introduced some more improvements in detection speed and more support for more flexible marker layouts, such as circular designs and makrers with empty regions inside their boundaries [3][4]. These developments have expanded the range of environments and applications in which AprilTags can be used. 

# AprilTag Detection: From Pixels to Marker Identification
Before any type of 3D pose estimation, an AprilTag must first be located and indentified within a camera image. This is done through a series of image processing operations, starting with the raw camera image and resulting in the marker's identification number and corner coordinates. The exact implementation depends on the version of AprilTag, but the following stages describe the general detection process used in AprilTag 2 [2]. 

## Image Preprocessing
The first step in the detection process is to convert the image the camera sees into grayscale. This removes any unnecessary color information while also preserving differences in brightness. The image may also be downsampled to reduce the number of pixels being processed, improving computational efficiency. 

The algorithm proceeds to apply adaptive thresholding to distinguish light and dark reasons. This is the process of calculating thresholds based on local pixel intensities which allows the detector to operate more reliably under uneven lighting conditions [2].

## Quadrilateral Detection
After the thresholding process, the algorithm proceeds to identify connected regions of light and dark pixels. Pixels belonigng to the same region are grouped together in a technique called connected-component labeling. From there, boundaries that are between neighboring light and dark regions are then extracted since they have the potential to be marker edges.

## Perspective Correction
We have to take into account the fact that AprilTags might be viewed from an angle, and its square shape can appear distored in a camera image. 

# From 2D Image Coordinates to 3D Pose Estimation

# Applications of AprilTags

# Limitations and Challenges

# Conclusion

# References