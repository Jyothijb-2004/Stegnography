1. Image Steganography using LSB Encoding and Decoding

A C-based command-line application that conceals secret text messages inside uncompressed 24-bit BMP images using the Least Significant Bit (LSB) steganography technique. The program embeds a magic signature, secret file extension, file size, and payload bit by bit without visibly altering the cover image, and extracts the hidden message back into a text file during decoding.

2. Features
* Lossless Visual Embedding: Modifies only the least significant bit of image pixel bytes, leaving the visual appearance of the cover image unchanged.
* Structured Metadata Encoding: Embeds a magic string identifier, secret file extension size/name, and payload size prior to the secret data for reliable extraction and validation.
* Capacity Verification: Checks that the cover BMP image has sufficient pixel capacity to hold the secret file and metadata before encoding.
* Modular Architecture: Separates encoding, decoding, CLI parsing, and shared data types across dedicated .c and .h modules.

3. Project Structure

 -> main.c          # Entry point; parses command-line flags (-e for encode, -d for decode)
 -> encode.c        # LSB encoding logic (BMP header copy, magic string, size & data embedding)
 -> encode.h        # Function declarations and EncodeInfo structure
 -> decode.c        # LSB decoding logic (magic string verification & bit-by-bit extraction)
 -> decode.h        # Function declarations and DecodeInfo structure
 -> common.h        # Shared constants (e.g., magic string definition)
 -> types.h         # Custom typedefs and return status enums
 -> beautiful.bmp   # Sample cover BMP image
 -> secret.txt      # Sample secret text file to hide
