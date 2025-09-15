# PNGStegoPELauncher_Module

## Overview

PNGStegoPELauncher_Module is a sophisticated steganography tool that demonstrates how to hide Windows executable files inside PNG image files. This project showcases advanced file embedding techniques and PowerShell-based payload extraction for cybersecurity research and educational purposes.

## Key Features

### Steganography Capabilities
- **PE File Embedding**: Hide any Windows executable (.exe or .dll) inside a PNG image
- **XOR Obfuscation**: Encrypt embedded payloads using dynamic XOR keys
- **PNG Structure Manipulation**: Modify PNG chunk structure to embed data without corrupting the image
- **Automatic Launcher Creation**: Generate shortcut files (.lnk) that extract and execute hidden payloads

### Technical Implementation
- **IDAT Chunk Manipulation**: Inserts encrypted payload into PNG's IDAT chunks
- **CRC32 Verification**: Maintains proper PNG chunk integrity with correct CRC checksums
- **PowerShell Integration**: Creates extraction commands using PowerShell for stealth execution
- **Dynamic Key Generation**: Uses randomized offsets within the PNG for XOR encryption keys

## How It Works

### 1. Embedding Process
The tool takes three inputs:
- **Source PNG**: A legitimate PNG image file
- **PE File**: The Windows executable to hide
- **Output Base**: Base name for generated files

### 2. Steganographic Process
1. **XOR Encryption**: The PE file is encrypted using a random byte from the PNG as the XOR key
2. **IEND Removal**: The PNG's IEND chunk (end marker) is temporarily removed
3. **IDAT Injection**: A new IDAT chunk containing the encrypted PE is inserted
4. **IEND Restoration**: The IEND chunk is restored to maintain PNG validity
5. **CRC Calculation**: Proper CRC checksums are calculated for the modified chunks

### 3. Launcher Creation
The tool automatically creates a Windows shortcut (.lnk) file that:
- Executes PowerShell with hidden window
- Reads the PNG file and extracts the embedded payload
- Decrypts the data using the stored XOR key
- Writes the executable to the temp directory
- Launches the extracted executable

## Architecture

### Core Components

#### PNG Manipulation Functions
- **PlantPEInPNG()**: Main embedding function that modifies PNG structure
- **RemoveBytesFromEnd()**: Safely removes IEND chunk from PNG files
- **CalculateCRC()**: Computes CRC32 checksums for PNG chunks
- **XorInputData()**: Encrypts/decrypts data using XOR cipher

#### Shortcut Generation
- **CreateShortcut()**: Generates Windows .lnk files with custom PowerShell commands
- **CreateLnkExtractionCommand()**: Builds the PowerShell extraction script
- **GenerateRandomString()**: Creates random filenames for extracted executables

#### Utility Functions
- **ExpandEnvironment()**: Resolves Windows environment variables
- **Console Color Functions**: Provides colored output for user feedback

## Usage

The tool is designed to be called via `rundll32.exe` with the following syntax:

```
rundll32.exe PNGStegoPELauncher_Module.dll,RunEmbedPERunDLL -i <input_pe> -png <input_png> -o <output_base>
```

### Parameters
- **-i**: Path to the input PE file (executable to hide)
- **-png**: Path to the source PNG image
- **-o**: Base name for output files (will generate .png and .lnk files)

### Example
```
rundll32.exe PNGStegoPELauncher_Module.dll,RunEmbedPERunDLL -i malware.exe -png sunset.png -o hidden_payload
```

This creates:
- `hidden_payload.png` - PNG with embedded executable
- `hidden_payload.lnk` - Shortcut that extracts and runs the executable

## Technical Details

### PNG Structure Modification
The tool manipulates PNG files at the chunk level:
- Preserves image visual integrity
- Maintains PNG format compliance
- Uses IDAT chunks (image data) to store payload
- Implements proper chunk boundaries and checksums

### Encryption Mechanism
- **Dynamic Key Selection**: XOR key is randomly chosen from PNG bytes
- **Offset Storage**: Key location is recorded for extraction
- **Non-Zero Validation**: Ensures XOR key is not zero (which would fail encryption)

### PowerShell Extraction
Generated PowerShell commands:
1. Read the entire PNG file into memory
2. Locate the XOR key at the recorded offset
3. Find the last IDAT chunk containing the payload
4. Extract and decrypt the data using XOR
5. Write the executable to the temporary directory
6. Execute the extracted file


## Build Requirements

- **Windows SDK**: For Windows API functions
- **Visual Studio**: C++ compiler with Windows development tools
- **Shell32.lib**: For shortcut creation functionality
- **Shlwapi.lib**: For path manipulation functions
- **Crypt32.lib**: For CRC and cryptographic functions

## Compilation Notes

The project is structured as a Windows DLL with the following considerations:
- Uses `__declspec(dllexport)` for the main function
- Implements proper DLL entry point (DllMain)
- Compatible with rundll32.exe calling convention
- Supports both debug and release builds

