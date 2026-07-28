# GAN-X-Ray-AI-Project
Designed and trained a DCGAN to generate 1,000+ synthetic chest X-ray images for underrepresented disease classes (Hernia, Pneumonia), stabilizing adversarial training with label smoothing and spectral normalization.
Implemented a two-phase transfer learning strategy on a pretrained ResNet50, raising macro F1-score from
0.532 to 0.735 and nearly doubling F1 for the rarest disease classes.
Fine-tuned GPT-2 to auto-generate structured radiology reports from classifier predictions, reducing training loss
from 4.27 to 1.76.
Key Technologies: PyTorch, torchvision, HuggingFace Transformers, ResNet50, DCGAN, GPT-2, OpenCV, Gradio,
scikit-learn
