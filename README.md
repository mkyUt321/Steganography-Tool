# Steganography-Tool

A Windows desktop tool that hides a file inside another file by concatenation, and detects and extracts embedded files by signature scanning.

> **Purpose:** Created for self-learning, and intended for education and forensics practice.

## Disclaimer
Use only on files you own or have permission to handle. The author is not liable for any misuse.

## Scope and limitations
- This is a learning demo, not a covert-communication or evasion tool.
- Hiding works by simply appending bytes, with no encryption or obfuscation. Anyone can find the hidden data by scanning for file signatures, which is exactly what this tool's extraction feature does.
- Many viewers ignore trailing data, so the cover file still opens normally. Security tools can flag this kind of anomaly.

## Features
- Hide a file inside another file (concatenation).
- Detect and extract embedded files by signature scanning.
- Supports multiple file types for extraction (below).

## Supported file types for extraction
| Type | Start marker | End marker |
|---|---|---|
| PDF | `%PDF` | `%%EOF` |
| HTML | `<html` | `</html>` |
| JPG / JPEG | `FF D8 FF` | `FF D9` |
| PNG | `89 50 4E 47 0D 0A 1A 0A` | `IEND` chunk (`49 45 4E 44 AE 42 60 82`) |
| GIF | `GIF8` | `3B` |
| SVG | `<svg` | `</svg>` |
| ZIP | `PK` local header | `PK` end record |

Unrecognized formats are saved with a `.bin` extension.

## How it works

### Hiding a file
The tool reads the cover file and the file to hide, then concatenates the two byte arrays into one output file.

<img width="540" alt="Hiding diagram" src="https://github.com/user-attachments/assets/fff6f9a2-4ee8-48e0-a142-d9a7ad1e1e10" />

### Extracting hidden files
The tool scans the combined file for known signatures (start/end markers) to locate embedded files.

<img width="540" alt="Extraction diagram" src="https://github.com/user-attachments/assets/878e17b5-beef-4556-98e5-a6a90f0d1a66" />

## Download
Get `SteganographyTool-v1.0.0-win-x64.zip` from the [Releases](../../releases) page, unzip it, and run `SteganographyTool.exe`.

- Windows 10/11 (x64). No .NET installation is required (self-contained build).
- The executable is not code-signed, so Windows SmartScreen may show a warning on first launch.
- A `SHA256SUMS.txt` file is attached to each release for verifying the download.

## Build from source
Requires the .NET 8 SDK on Windows.

```
dotnet publish SteganographyTool/SteganographyTool.vbproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:DebugType=none
```

## Usage

### Hiding a File

1. Open the application.
2. Navigate to the "Create Steganography" form.
3. Click the "Select Cover File" button to choose the file that will hide another file.
4. Click the "Select File to Hide" button to choose the file you want to hide.
5. Click the "Create" button to combine the files and save the resulting file.

### Extracting Hidden Files

1. Open the application.
2. Navigate to the "Extract Steganography" form.
3. Select the file from which you want to extract hidden files.
4. The application will display a list of detected hidden files.
5. Double-click on a file in the list to save it to your desired location.
6. Alternatively, click the "Download All" button to save all detected hidden files to a selected folder.

## License
MIT License. See [LICENSE](./LICENSE).
