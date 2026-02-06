# steganography

# 🖼️ Image Steganography Using Python

## 📌 Overview

This project demonstrates **image steganography**, a technique used to hide secret information inside an image. Using Python and OpenCV, a confidential message is embedded directly into pixel values of an image and later extracted using a passcode.

The goal of this project is to understand how data hiding works at the pixel level and how steganography can be applied in basic cybersecurity and information-hiding scenarios.

---

## 🎯 Objectives

* Hide secret text inside an image
* Protect hidden data using a passcode
* Extract the hidden message only after successful authentication
* Demonstrate basic steganography concepts

---

## ⚙️ Features

* Message embedding inside an image
* Passcode-based protection
* Image-based encryption and decryption
* Uses pixel manipulation (RGB channels)
* Simple command-line interaction

---

## 🛠️ Technologies Used

* **Programming Language:** Python 3
* **Image Processing:** OpenCV (`cv2`)
* **Operating System:** Windows / Linux
* **Libraries Used:**

  * `cv2`
  * `os`

---

## 📂 Project Structure

```
├── stego.py              # Main steganography script
├── mypic.jpg             # Original input image
├── encryptedImage.jpg    # Output image with hidden data
└── README.md             # Project documentation
```

---

## 🚀 How to Run the Project

### 1️⃣ Install Required Dependency

```bash
pip install opencv-python
```

### 2️⃣ Place an Image

* Add an image named `mypic.jpg` in the project directory
* You may rename the image but must update the file path in the code

### 3️⃣ Run the Script

```bash
python stego.py
```

### 4️⃣ Follow the Prompts

* Enter the **secret message**
* Set a **passcode** for encryption
* Enter the same passcode to decrypt the message

---

## 🔐 Working Principle

* Each character of the message is converted into its ASCII value
* ASCII values are stored inside RGB pixel channels
* Pixel positions are incremented sequentially
* During decryption, pixel values are read back and converted to characters
* Decryption succeeds only if the correct passcode is entered

---

## ⚠️ Limitations

* Message length is limited by image size
* Image quality may slightly change
* Not suitable for high-security real-world use

---

## ⚠️ Disclaimer

This project is intended **for educational purposes only** to demonstrate basic steganography concepts. It should not be used for real-world secure communication without stronger encryption techniques.

---

## 📘 Use Cases

* Academic cybersecurity projects
* Learning steganography fundamentals
* Data hiding demonstrations
* Image processing practice
