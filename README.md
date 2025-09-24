# 🥜 Pistachio Image Generation with GANs  

## 📌 Project Overview  
This project applies a **Generative Adversarial Network (GAN)** to the **Pistachio image dataset**.  
The goal is to train a deep learning model that can **generate synthetic Pistachio images** that resemble the real dataset.   

---

## 🔎 Workflow  

### 1. Dataset Preparation  
- Extracted `B_23.zip` containing Pistachio images.  
- Resized all images to **100×100 pixels**.  
- Normalized pixel values to **[-1, 1]** for stable GAN training.  

### 2. GAN Architecture  
- **Generator**:  
  - Input: random noise vector (size 100).  
  - Several dense & reshape layers.  
  - Upsampling layers to generate 100×100×3 images.  

- **Discriminator**:  
  - Input: 100×100×3 image.  
  - Convolutional layers to detect features.  
  - Dense + sigmoid output (real or fake classification).  

- **Loss Function**: Binary Crossentropy.  
- **Optimizer**: Adam.  

### 3. Training Process  
- Trained the GAN iteratively:  
  - Generator tries to fool the Discriminator.  
  - Discriminator learns to distinguish between real and fake images.  
- After each epoch, generated sample images are saved to visualize progress.  

### 4. Evaluation  
- Used **visual inspection** of generated images across epochs.  
- GAN performance monitored by improvement of synthetic images quality.  

---

## 📊 Key Insights  
- GAN successfully learns from Pistachio dataset distribution.  
- Generated images improve in quality after several epochs, though some noise remains.  
- Training stability is a challenge — common in GANs due to adversarial setup.  

---

## ✅ Conclusion  
- This project demonstrates the use of **GANs for image generation**.  
- With limited dataset size, GAN can still produce **realistic-looking Pistachio images**.  
- Results can be further improved with:  
  - More training epochs,  
  - Advanced GAN variants (DCGAN, WGAN),  
  - Larger and more diverse dataset. 
