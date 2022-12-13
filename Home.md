# MR_Geometry Module

## Summary
This module analyses the Philips Geometry QA data. It outputs the displacements of beads in the phantom in 7 axial planes in three orthogonal directions.

## Status
Released/Not released/etc

## Dependencies
### Packages (apt/yum)

None

### Packages (pip)

* pylab
* numpy
* pydicom
* scikit-image
* matplotlib

## Acquisition protocol

## Selector

### input data

### config

### meta

### rules

## Analysis
First a rigid registration is performed based on the slice at z=0, center region of beads. This is to account for positioning variation.
Secondly, the position of the beads in the images is calculated in 3D.
The distance of the reconstructed position w.r.t. the expected position from the phantom geometry is determined.
The data is grouped in a center region (corresponding to a typical region of a radiotherapy target) and a peripheral region (corresponding to the body contour of a patient).
Distribution of beads are generated, and the average and standard deviation of the displacement of the beads per slice are calculated. 

## Results
1) A displacement map is made of each image. The expected position of the beads are shown as well (blue crosses).
2) Distributions of displacements of beads per image are generated.
3) Mean and standard deviation values are calculated per region (center/body) per slice.
