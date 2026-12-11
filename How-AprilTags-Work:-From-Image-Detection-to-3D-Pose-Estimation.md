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
Since their first introduction in 2011, AprilTags have undergone numerous improvements. Introduced in 2016, AprilTag 2 was introduced as a redesign of the detection algorithm to improve computational efficiency and detection reliability while simultaneosuly retaining the original encoding scheme [2]. 

Later on, AprilTag 3 introduced some more improvements in detection speed and more support for more flexible marker layouts, such as circular designs and makrers with empty regions inside their boundaries [3][4]. These developments have expanded the range of environments and applications in which AprilTags can be used. 

# AprilTag Detection: From Pixels to Marker Identification
Before any type of 3D pose estimation, an AprilTag must first be located and indentified within a camera image. This is done through a series of image processing operations, starting with the raw camera image and resulting in the marker's identification number and corner coordinates. The exact implementation depends on the version of AprilTag, but the following stages describe the general detection process used in AprilTag 2 [2]. 

## Image Preprocessing
The first step in the detection process is to convert the image the camera sees into grayscale. This removes any unnecessary color information while also preserving differences in brightness. The image may also be downsampled to reduce the number of pixels being processed, improving computational efficiency. 

The algorithm proceeds to apply adaptive thresholding to distinguish light and dark reasons. This is the process of calculating thresholds based on local pixel intensities which allows the detector to operate more reliably under uneven lighting conditions [2].

## Quadrilateral Detection
After the thresholding process, the algorithm proceeds to identify connected regions of light and dark pixels. Pixels belonigng to the same region are grouped together in a technique called connected-component labeling. AprilTag 2 uses a union-find algorithm to efficiently identify these components [2]. 

Boundaries separating neighboring light and dark components are then collected. The detector attempts to fit four straight lines to these boundaries, forming a quadrilateral, or four-sided polygon.

Since AprilTags are square, their boundaries generally appear as quadrilaterals when viewed from different camera angles. Candidate shapes that fail the geometric constraints are rejected [2].

## Perspective Correction
An AprilTag viewed from an angle may appear distorted, causing its square shape to resemble a trapezoid. To account for this, the detector estimates a homography, a projective transformation relating points on the original square marker to their locations in the camera image.

The homography is represented by a 3×3 matrix, H, which maps points between the marker plane and the image plane:

H\begin{bmatrix}x\y\1\end{bmatrix}
$$

Here, ((x,y)) represents a point on the marker plane, ((u,v)) is its corresponding image coordinate, and (s) is a scale factor.

By accounting for perspective distortion, the detector can locate the expected positions of the marker's binary cells and sample their pixel intensities [1][2].

# Binary Decoding and Identification 

Once the binary pattern is extracted, the detector compares it against valid codes in the selected tag family. The algorithm considers the marker's possible rotations and uses Hamming distance to identify the closest valid code.

If the observed pattern differs from a valid code by no more than the permitted number of bits, the marker is accepted and assigned an ID. Otherwise, the candidate is rejected [2].

The final detection provides the marker's ID and four corner coordinates in pixels. These corner coordinates are essential for the next step: estimating the marker's 3D pose.

# From 2D Image Coordinates to 3D Pose Estimation

While AprilTag detection identifies a marker's location in an image, pose estimation determines its position and orientation relative to the camera.

A six-degree-of-freedom pose consists of three translational components, representing movement along the X, Y, and Z axes, and three rotational components describing the object's orientation.

## Camera Calibration 

Before estimating a pose, the camera's internal properties must be known. These are represented by the camera intrinsic matrix:

$$
K =
\begin{bmatrix}
f_x & 0 & c_x\
0 & f_y & c_y\
0 & 0 & 1
\end{bmatrix}
$$

Here, (f_x) and (f_y) are the focal lengths expressed in pixels, while (c_x) and (c_y) represent the camera's principal point, usually near the image center.

These parameters can be determined through camera calibration, often using photographs of a checkerboard taken from different angles. Calibration also estimates lens distortion, which should be accounted for during pose estimation [5].

## Connecting 2D and 3D Coordinates

Suppose an AprilTag has a known side length (L). With the tag's center defined as the origin of its coordinate system, the four corners can be represented as:

$$
(-L/2,L/2,0),\quad (L/2,L/2,0)
$$

$$
(L/2,-L/2,0),\quad (-L/2,-L/2,0)
$$

The Z-coordinate is zero because all four corners lie on the same flat plane.

These known 3D coordinates correspond to the four pixel coordinates obtained during detection. Their relationship follows the perspective projection model:

K\begin{bmatrix}R&t\end{bmatrix}
\begin{bmatrix}X\Y\Z\1\end{bmatrix}
$$

Here, (R) is a 3×3 rotation matrix describing the marker's orientation, and (t) is a 3D translation vector describing its position relative to the camera. The equation omits lens distortion for simplicity [6].

## Solving for the Pose

With the known 3D corners, their corresponding 2D image coordinates, and the calibrated camera parameters, a Perspective-n-Point (PnP) solver can estimate the rotation and translation.

OpenCV provides the solvePnP() function for this purpose. For square planar markers, the SOLVEPNP_IPPE_SQUARE method is specifically designed for estimating pose from four corresponding corners [6].

For example, consider a front-facing AprilTag with a physical side length of 0.16 m. If its observed width is 160 pixels and the camera's focal length is 800 pixels, its approximate distance along the camera's optical axis can be estimated using:

$$
Z \approx \frac{f_xL}{w}
=\frac{800(0.16)}{160}
=0.80\text{ m}
$$

This simplified relationship assumes the marker faces the camera directly and ignores lens distortion. For tilted markers, the PnP solver uses the individual corner coordinates to estimate both position and orientation.

The resulting transformation is expressed as:

$$
\mathbf{X}{camera}=R\mathbf{X}{tag}+t
$$

This transformation converts a point from the AprilTag's local coordinate system into the camera's coordinate system. It is useful for determining how far away the marker is and how it is rotated relative to the camera [6].

# Practical Implementation Using Python and OpenCV



# Applications of AprilTags

# Limitations and Challenges

# Conclusion

# References