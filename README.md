Image Encryption Tool
A Python-based desktop application that allows users to encrypt and decrypt images using two simple methods: XOR operation and pixel swapping. Designed with a graphical user interface (GUI) using Tkinter, this tool is ideal for educational purposes, beginner cryptography projects, or basic image obfuscation tasks.
Features
 Encrypt and decrypt images using:
 XOR operation with a user-defined numeric key
 Pixel swapping in 2×2 blocks for reversible distortion
 Supports common image formats: .jpg, .png, .bmp
 Intuitive GUI built with Tkinter
 Message box notifications for success and error handling
Requirements
 Python 3.x
 Required libraries:
pip install pillow numpy


How to Use
 Run the script:
python image_encryption_tool.py
 Use the GUI to:
 Browse and select an image file
 Choose the encryption method (xor or swap)
 Enter a numeric key (only required for XOR)
 Click "Encrypt" or "Decrypt" to process the image
 The processed image will be saved in the same directory as the original with a modified filename:
 image_encrypt.png
 image_decrypt.png
Method Details
 XOR Operation: Applies a bitwise XOR to each pixel using the provided key. Reversible only with the same key.
 Pixel Swapping: Swaps diagonally opposite pixels in 2×2 blocks. Reversible without a key.
File Structure
 load_image(path): Loads and converts image to RGB NumPy array save_image(data, size, path): Saves NumPy array back to image
 xor_operation(data, key): Performs XOR encryption/decryption
 swap_pixels(data): Swaps pixels for visual distortion
 process_image(...): Main function to handle image transformation
 GUI elements: File selection, method choice, key input, action buttons
