
# StegX

StegX is a privacy-focused image steganography application for hiding and revealing text or images inside a PNG cover image. It combines AES-GCM encryption, least-significant-bit (LSB) embedding, QR key sharing, and an optional Android application built with Capacitor.

## Features

- Hide encrypted text inside a cover image
- Hide one image inside another image
- AES-GCM encryption with a passphrase
- Optional message expiry
- Optional one-time decode locking
- Optional device-bound message access
- Generate and scan QR codes for encryption keys
- Cover-image suitability analysis
- Message compression and language detection
- In-browser and Capacitor-based Android workflows
- Responsive React interface

## How It Works

1. A text message is optionally compressed and encrypted in the browser with AES-GCM.
2. The encrypted payload is embedded into the red, green, and blue channels of the cover image using LSB steganography.
3. The result is exported as a PNG file.
4. StegX extracts the payload from the PNG and decrypts it with the matching passphrase.

For text messages, StegX includes an additional payload header with timestamps, expiry settings, device binding, and a one-time-use marker. Hidden-image payloads include the embedded image type and file data.

## Requirements

- Node.js 18 or newer
- npm
- Android Studio and JDK 17 or newer for Android builds

## Web Development

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Create a production build:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Android

StegX is configured for Capacitor with the Android project stored in `android/`.

Build the web application and synchronize it to Android:

```bash
npm run build
npx cap sync android
```

Open the project in Android Studio:

```bash
npx cap open android
```

You can also run the app through Android Studio or build an APK using Gradle:

```bash
cd android
./gradlew assembleDebug
```

The debug APK is written under `android/app/build/outputs/apk/debug/`.

## Usage

### Encode text

1. Open **Encode Message**.
2. Choose **Text** mode.
3. Select a cover image.
4. Enter the hidden message and encryption key.
5. Optionally enable device binding, expiry, or one-time use.
6. Generate the stego PNG and download or share it.

### Encode an image

1. Open **Encode Message**.
2. Choose **Image** mode.
3. Select a cover image and the image to hide.
4. Generate the resulting PNG.

### Decode

1. Open **Decode Image**.
2. Choose text or image mode.
3. Select the stego image.
4. Enter the key manually or scan/import a key QR code.
5. Download or view the extracted result.

## Security Notes

- The passphrase is not stored in the generated image.
- Keep the passphrase or QR key separate from the stego image.
- Encryption protects the payload, but successful steganography does not guarantee that no one can detect that an image contains hidden data.
- LSB changes can be removed or corrupted by resizing, re-compression, screenshots, and format conversion. Use PNG output and avoid editing the generated image.
- Device binding is tied to browser or app local storage and does not replace a strong passphrase.
- Expiry and one-time-use protection are enforced locally and require the user's local data to remain available.
- This project provides application-level security features; it has not been independently audited.

## Project Structure

```text
src/
  components/       Reusable interface components
  lib/              Encryption, compression, image analysis, and steganography logic
  pages/            Home, encode, decode, and settings screens
android/            Capacitor Android project
public/             Static assets
```

## Technology

- React 18
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui and Radix UI
- Web Crypto API
- Capacitor 7
- jsQR and React QR Scanner
