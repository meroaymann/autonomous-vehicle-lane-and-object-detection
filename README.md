
# Autonomous Vehicle Lane and Object Detection

## Overview

This project was developed as part of the Computer
Vision course at the German International
University (GIU).

The project focuses on detecting road lane markings
and object boundaries from driving video footage
using classical computer vision and image
processing techniques.

OpenCV was used to process individual video frames,
enhance image quality, reduce noise, detect edges,
and highlight lane markings and object boundaries.

The project explores fundamental computer vision
techniques relevant to autonomous vehicle perception
and intelligent transportation systems.

## Project Objectives

- Process real driving video footage.
- Apply image enhancement techniques.
- Explore frequency-domain image processing.
- Reduce image noise while preserving visual details.
- Detect road lane markings.
- Identify object edges and boundaries.
- Apply classical computer vision algorithms.
- Overlay detected features onto original video frames.
- Explore Hough Transform for lane detection.
- Investigate potential applications in autonomous
  vehicle perception.

## Input Data

The project uses driving video footage containing
road scenes, lane markings, and surrounding objects.

Each video frame is processed individually using
image processing and computer vision techniques.

## Project Methodology

### Phase 1: Video Frame Processing

Processed individual frames from the driving video
to prepare them for image enhancement, filtering,
and feature detection.

### Phase 2: Histogram Equalization

Applied histogram equalization to improve image
contrast and enhance the visibility of important
visual features.

This technique supports the identification of
road markings and object boundaries.

### Phase 3: Fourier Transform

Applied Fourier Transform to explore image
representation in the frequency domain.

Frequency-domain processing provides an alternative
approach to analyzing image structures and
frequency components.

### Phase 4: Median Filtering

Applied median filtering to reduce image noise
while preserving important edges and structural
details.

This step supports clearer feature detection
in processed video frames.

### Phase 5: Canny Edge Detection

Used the Canny edge detection algorithm to
identify significant intensity changes and
highlight edges within video frames.

The detected edges represent visual features
such as:

- Road lane markings
- Object boundaries
- Roadside structures
- Other visible edges within the driving scene

### Phase 6: Edge and Contour Visualization

Overlaid detected edges and contours onto
the original video frames.

This visualization highlights important
structural features within the driving
environment.

### Phase 7: Hough Transform (Bonus Stage)

Implemented Hough Transform as an additional
technique for detecting road lane markings.

The technique was explored to improve lane
line identification under varying lighting
conditions.

## Computer Vision Pipeline

The project combines the following processing
stages:

1. Driving video input
2. Individual frame processing
3. Histogram equalization
4. Fourier Transform
5. Median filtering
6. Canny edge detection
7. Edge and contour visualization
8. Hough Transform for lane detection
9. Processed video output

## Techniques Used

| Technique | Purpose |
|---|---|
| Histogram Equalization | Image contrast enhancement |
| Fourier Transform | Frequency-domain image analysis |
| Median Filtering | Noise reduction and edge preservation |
| Canny Edge Detection | Detection of significant image edges |
| Contour Visualization | Highlighting object boundaries |
| Hough Transform | Detection of lane line structures |
| Frame-by-Frame Processing | Analysis of driving video footage |
| Image Overlay | Visualization of detected features |

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Computer vision implementation |
| OpenCV | Image processing and video analysis |
| Fourier Transform | Frequency-domain processing |
| Classical Computer Vision | Lane and boundary detection |

## Key Features

- Driving video analysis
- Frame-by-frame video processing
- Image contrast enhancement
- Histogram equalization
- Frequency-domain image processing
- Fourier Transform
- Median filtering
- Noise reduction
- Canny edge detection
- Road lane marking detection
- Object boundary detection
- Edge and contour overlays
- Hough Transform lane detection
- Processed video visualization

## Results and Visualizations

### Original Driving Frame

![Original Frame](screenshots/original-frame.png)

### Histogram Equalization

![Histogram Equalization](screenshots/histogram-equalization.png)

### Fourier Transform

![Fourier Transform](screenshots/fourier-transform.png)

### Canny Edge Detection

![Canny Edge Detection](screenshots/canny-edge-detection.png)

### Median Filtering

![Median Filtering](screenshots/median-filtering.png)

### Hough Transform

![Hough Transform](screenshots/hough-transform.png)

### Final Processed Output

![Final Output](screenshots/final-output.png)

## Potential Applications

- Autonomous vehicle perception research
- Intelligent transportation systems
- Road lane detection
- Driving scene analysis
- Advanced driver assistance research
- Road environment visualization
- Computer vision research

## Limitations

Classical edge-based detection techniques may
be affected by:

- Poor lighting conditions
- Shadows and reflections
- Faded road markings
- Weather conditions
- Image noise
- Complex road environments
- Occluded lane markings

Object boundary detection does not necessarily
provide object classification or semantic
understanding.

This project is an academic computer vision
prototype and is not intended for safety-critical
autonomous vehicle operation.

## Project Outcomes

The project demonstrates the application of
classical computer vision techniques to driving
video footage.

Image enhancement, frequency-domain processing,
noise reduction, and edge detection were applied
to highlight lane markings and object boundaries.

The additional Hough Transform stage explored
line-based lane detection techniques relevant
to autonomous vehicle perception research.

## Skills Developed

- Computer Vision
- Python Programming
- OpenCV
- Image Processing
- Video Processing
- Image Enhancement
- Frequency-Domain Analysis
- Fourier Transform
- Edge Detection
- Noise Reduction
- Feature Detection
- Hough Transform
- Analytical Thinking

## Project Information

- University: German International University (GIU)
- Course: Computer Vision
- Duration: April 2025
- Project Type: Academic Computer Vision Project
- Domain: Autonomous Vehicle Perception
- Approach: Classical Image Processing

## References

- OpenCV Official Documentation
- https://docs.opencv.org/

- OpenCV Canny Edge Detection
- https://docs.opencv.org/4.x/da/d22/tutorial_py_canny.html

- OpenCV Hough Line Transform
- https://docs.opencv.org/4.x/d6/d10/tutorial_py_houghlines.html

