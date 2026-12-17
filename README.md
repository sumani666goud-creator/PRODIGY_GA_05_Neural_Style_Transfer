# ARTIFY — Neural Style Studio 🎨

**Transform ordinary photographs into artistic creations using Deep Learning.**

ARTIFY is an interactive Neural Style Transfer application that combines the content of one image with the artistic style of another using a pretrained VGG19 convolutional neural network.

## ✨ Features

- Upload any content photograph.
- Upload an artistic style reference.
- Transfer artistic textures, patterns, and colours.
- Adjust the number of refinement iterations.
- Preview and generate stylized artwork through an interactive web interface.
- Compare the original content, style reference, and final output.

## 🧠 How It Works

ARTIFY uses Neural Style Transfer (NST), a deep learning technique that combines:

1. **Content Representation:** Preserves the important structures and objects in the original photograph.
2. **Style Representation:** Captures artistic patterns and textures using Gram matrices.
3. **Optimization:** Uses gradient-based optimization to generate an image that combines both representations.

## 🛠️ Technologies Used

- Python
- TensorFlow
- VGG19 (pretrained on ImageNet)
- NumPy
- Matplotlib
- Pillow
- Gradio

## 📂 Project Structure

```text
PRODIGY_GA_05_Neural_Style_Transfer/
│
├── PRODIGY_GA_05_Neural_Style_Transfer.ipynb
├── ARTIFY_Comparison.png
├── ARTIFY_Final_Result.png
├── Content_Image.jpg
├── Style_Reference.jpg
├── README.md
└── requirements.txt
```

## 🚀 How to Run

1. Open the notebook using Google Colab.
2. Enable GPU acceleration if available.
3. Run the notebook cells in sequence.
4. Launch the Gradio application.
5. Upload a content image and a style reference.
6. Adjust the refinement iterations and generate your artwork.

## 🖼️ Sample Output

The project includes a comparison of the original photograph, artistic reference, and generated result.

![ARTIFY Comparison](ARTIFY_Comparison.png)

## 🎯 Internship Task

**Organization:** ProDigy Infotech

**Track:** Generative AI

**Task:** GA-05 — Neural Style Transfer

## 👩‍💻 Author

Developed as part of the ProDigy Infotech Generative AI Internship.
