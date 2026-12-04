# **Digital Image Processing – Viva One-Liner Notes**

**Goal:** Just remember what each topic does. Every topic is explained in one simple sentence that you can directly speak in your viva.

## **Module 1: Digital Image Fundamentals**

| Topic                                       | Easy one-line answer for viva                                                                        |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| History of Image Processing                 | It explains how image processing started and how it developed over time.                             |
| Applications of Image Processing            | It is used in medical imaging, satellite images, face recognition, security cameras and photography. |
| Elements of Digital Image Processing System | These are the hardware and software components used to capture, process, store and display images.   |
| Image Sampling                              | It converts an image into small pixels.                                                              |
| Image Quantization                          | It assigns a brightness or colour value to each pixel.                                               |
| Neighbors of Pixels                         | It identifies the pixels surrounding a particular pixel.                                             |
| Connectivity                                | It tells whether two pixels are connected to each other.                                             |
| Distance Measures                           | It calculates the distance between two pixels.                                                       |
| Linear Operations                           | These are image operations where the output changes proportionally with the input.                   |
| Non-Linear Operations                       | These are image operations where the output does not change proportionally with the input.           |

## **Module 2: Image Enhancement and Filtering**

### **A. Spatial Domain**

| Topic                         | Easy one-line answer for viva                                                    |
| ----------------------------- | -------------------------------------------------------------------------------- |
| Image Enhancement             | It improves the appearance and quality of an image.                              |
| Gray Level Transformations    | It changes the brightness of an image.                                           |
| Histogram Processing          | It improves image contrast by adjusting pixel brightness distribution.           |
| Arithmetic Operations         | It uses addition, subtraction, multiplication and division to modify images.     |
| Logical Operations            | It uses AND, OR and NOT operations to combine or modify images.                  |
| Spatial Filters               | These are used to improve an image by changing pixel values using nearby pixels. |
| Smoothing Filters             | They remove noise and make an image look smoother or blurrier.                   |
| Sharpening Filters            | They make image edges and details clearer.                                       |
| Combining Enhancement Methods | It uses multiple image enhancement techniques together to improve image quality. |

### **B. Frequency Domain**

| Topic                               | Easy one-line answer for viva                                                        |
| ----------------------------------- | ------------------------------------------------------------------------------------ |
| Fourier Transform                   | It converts an image from the normal image form into frequency form.                 |
| Frequency Domain                    | It represents an image using its low and high frequency information.                 |
| Frequency Domain Smoothing Filters  | They remove unwanted noise and details from an image.                                |
| Frequency Domain Sharpening Filters | They highlight edges and fine details in an image.                                   |
| Homomorphic Filtering               | It improves image brightness and contrast by separating lighting from image details. |

## **Module 3: Image Restoration**

| Topic                                 | Easy one-line answer for viva                                                         |
| ------------------------------------- | ------------------------------------------------------------------------------------- |
| Image Degradation                     | It means the image becomes damaged or unclear due to noise, blur or other problems.   |
| Image Restoration                     | It tries to recover the original image from a damaged image.                          |
| Degradation/Restoration Model         | It explains how an image gets damaged and how we can recover it.                      |
| Noise Models                          | They describe different types of unwanted disturbances in an image.                   |
| Spatial Filtering for Noise           | It removes unwanted noise directly from the image using filters.                      |
| Periodic Noise Reduction              | It removes repeating patterns or disturbances from an image using frequency filters.  |
| Linear Position-Invariant Degradation | It describes image damage where the same blur effect is applied throughout the image. |
| Estimation of Degradation Function    | It estimates how an image became blurred or damaged.                                  |
| Inverse Filtering                     | It tries to recover the original image by reversing the blurring effect.              |
| Wiener Filtering                      | It reduces noise and blur while trying to recover the original image.                 |
| Constrained Least Square Filtering    | It restores an image by reducing errors while controlling unwanted noise.             |
| Geometric Mean Filter                 | It restores an image by combining inverse and Wiener filtering approaches.            |
| Geometric Transformations             | They change the position, size, rotation or shape of an image.                        |

## **Module 4: Image Compression and Segmentation**

### **A. Image Compression**

| Topic                    | Easy one-line answer for viva                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------ |
| Image Compression        | It reduces the file size of an image to save storage and transmission time.                      |
| Redundancy               | It means unnecessary or repeated information in an image.                                        |
| Inter-pixel Redundancy   | It means nearby pixels contain similar information.                                              |
| Psycho-visual Redundancy | It means some image details are not easily noticed by human eyes.                                |
| Lossless Compression     | It reduces image size without losing any original information.                                   |
| Predictive Coding        | It compresses an image by storing the difference between actual and predicted pixel values.      |
| Entropy Coding           | It compresses an image by assigning shorter codes to frequently occurring values.                |
| Lossy Compression        | It reduces image size by removing some image information permanently.                            |
| Transform Coding         | It converts image data into another form to remove unnecessary information and reduce file size. |

### **B. Image Segmentation**

| Topic                        | Easy one-line answer for viva                                                           |
| ---------------------------- | --------------------------------------------------------------------------------------- |
| Image Segmentation           | It divides an image into different parts or objects.                                    |
| Detection of Discontinuities | It detects sudden changes in brightness, such as edges and lines.                       |
| Edge Linking                 | It connects broken edges to form complete boundaries.                                   |
| Boundary Detection           | It identifies the outer edges of objects in an image.                                   |
| Thresholding                 | It separates objects from the background using brightness values.                       |
| Global Thresholding          | It uses one fixed brightness value to separate objects from the background.             |
| Adaptive Thresholding        | It uses different brightness values for different image areas.                          |
| Region-Based Segmentation    | It divides an image into regions based on similar properties like colour or brightness. |

## **Most important differences for viva**

These are commonly confused, so remember these simple differences.

| Terms                                | Difference                                                                                   |
| ------------------------------------ | -------------------------------------------------------------------------------------------- |
| Sampling vs Quantization             | Sampling decides the number of pixels; quantization decides their brightness values.         |
| Enhancement vs Restoration           | Enhancement makes an image look better; restoration tries to recover the original image.     |
| Smoothing vs Sharpening              | Smoothing reduces noise; sharpening highlights details and edges.                            |
| Spatial vs Frequency Domain          | Spatial works directly on pixels; frequency domain works on image frequencies.               |
| Lossless vs Lossy                    | Lossless keeps all original information; lossy removes some information.                     |
| Global vs Adaptive Thresholding      | Global uses one threshold; adaptive uses different thresholds in different areas.            |
| Edge Detection vs Boundary Detection | Edge detection finds sudden changes; boundary detection identifies the outline of an object. |
| Linear vs Non-Linear                 | Linear follows proportional operations; non-linear does not.                                 |

## **Quick revision: Remember these 10 words**

If you forget everything else, remember what these basic terms do:

1. **Sampling** = Creates pixels.
2. **Quantization** = Gives brightness values.
3. **Enhancement** = Improves appearance.
4. **Filtering** = Removes noise or improves details.
5. **Histogram** = Shows brightness distribution.
6. **Fourier Transform** = Converts image into frequency form.
7. **Restoration** = Recovers damaged images.
8. **Compression** = Reduces image size.
9. **Segmentation** = Divides an image into parts.
10. **Thresholding** = Separates objects from background.

**Viva tip:** Don't try to explain complicated definitions. First tell the examiner what the technique does. If they ask for an example, give a simple real-life example.
