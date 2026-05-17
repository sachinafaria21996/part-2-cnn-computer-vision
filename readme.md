# Task 6: CNN Concept Explanation

## What is convolution?

 - Convolution is a mathematical operation where a small grid (called a filter or kernel) slides across an image. 
 - As it slides, it multiplies its own values with the pixel values beneath it to create a new, filtered image (a feature map). - - This process helps the computer detect specific visual patterns like edges, corners, textures, and eventually complex shapes like dents or scratches.

## Why is pooling used?

- Pooling shrinks the physical dimensions (width and height) of the feature maps created by convolution. 
- By taking only the most important information from a small section (e.g., the brightest pixel in a 2x2 grid, known as Max Pooling), it reduces the computational power required to train the model. 
- More importantly, it makes the model "translation invariant," meaning it can recognize a defect even if it is slightly shifted to the left or right in the image.

## Why is ReLU commonly used in CNNs?

- ReLU (Rectified Linear Unit) is an activation function that looks at the feature maps and simply turns all negative numbers to zero, while leaving positive numbers unchanged.
- It is used because it is highly computationally efficient and solves the "vanishing gradient" problem, allowing deep neural networks to learn faster and more effectively than older functions like Sigmoid or Tanh.

## Why are CNNs better than regular feed-forward networks for image data?
- Regular feed-forward networks require images to be "flattened" into a single, long 1D line of pixels before they can be processed.
- This instantly destroys the spatial relationships between pixels (how a pixel relates to the one above, below, or next to it). CNNs process images in their original 2D grid structure, preserving the spatial layout. 
- This allows them to understand how local pixels group together to form meaningful shapes, which is crucial for computer vision tasks.