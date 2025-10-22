FaceBlend: Comparative Blending for Face Swaps 🎭

🌟 Project Overview

FaceBlend is a computer vision and image processing project that implements a full face-swapping pipeline. The central goal is to rigorously analyze and compare different image blending techniques—specifically Alpha Blending and Poisson Blending (Seamless Cloning)—to determine the most effective method for generating photorealistic and seamless composite images.

This repository serves as both a functional tool and an empirical study on minimizing visual artifacts and boundary inconsistencies in face manipulation tasks.

⚙️ Core Modules & Techniques

The project is structured around the sequential steps required for high-quality face swapping:

Face and Landmark Detection:

Utilizes the dlib library and a pre-trained shape predictor to accurately locate the face and identify 68 key facial landmarks. This provides the necessary coordinates for precise alignment.

Image Warping:

Applies Affine Transformations based on the detected landmarks to geometrically transform the source face, ensuring it matches the pose and scale of the target face.

Mask Generation:

Generates a precise convex hull mask around the warped source face to isolate the features that need to be transferred.

Comparative Blending (The Focus):

Alpha Blending: A linear approach for feathering the mask boundary.

Poisson Blending (Seamless Cloning): A gradient-domain technique from OpenCV that solves a Poisson equation to ensure the gradients of the swapped region match the gradients of the background, often yielding superior results.

🚀 Getting Started

These instructions will get a copy of the project up and running on your local machine.

Prerequisites

This project requires Python 3.x and the packages listed in requirements.txt.

# Ensure you are in your project directory
# and have activated your virtual environment (.venv)
pip install -r requirements.txt


Running the Code

Place Images: Add your source image (the face you want to swap in) and your target image (the face you want to swap onto) into the designated inputs/ directory.

Choose a Script:

To run the Poisson Blending implementation:

python faceblend-main/mask-selection-poisson.py


To run the Alpha Blending or analyze the results, open the Jupyter Notebooks:

jupyter notebook faceblend-main/alpha_blending.ipynb


Check Outputs: The results, comparing both blending methods, will be saved in the outputs/ directory.

📂 Repository Structure

.
├── .gitignore             # Ignores environment and large model files
├── README.md              # This file
├── requirements.txt       # Project dependencies
├── faceblend-main/
│   ├── inputs/            # Directory for source/target images
│   ├── outputs/           # Directory where results are saved
│   ├── alpha_blending.ipynb  # Notebook for Alpha Blending analysis
│   ├── seamlessclone.ipynb   # Notebook for Poisson Blending exploration
│   └── mask-selection-poisson.py  # Primary Python script for Poisson blend
└── ... (other files, data, and models)


📝 Dependencies

opencv-python

dlib

numpy

jupyter

... (see requirements.txt for the full list)

For another resource on open-source face swapping tools, check out this video: BEST Open Source AI Face Swapper and Lip Sync Tool (Face Fusion).
