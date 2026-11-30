# SkyAR GUI

A desktop interface for the SkyAR video sky-replacement workflow. The application provides controls for selecting a source video, choosing a replacement sky image or video, selecting presets, adjusting visual parameters, and saving the processed result.

## Features

- Select an input video and preview its first frame.
- Select a custom skybox image or video.
- Choose from available presets, including rainy, sunny, cloudy, galaxy, sunset, and other bundled configurations.
- Adjust relighting, recoloring, and skybox center-crop parameters.
- Toggle preview, rain, halo, and automatic light-matching options.
- Choose an output path for the processed video.

## Technology

- Python
- Tkinter and CustomTkinter
- OpenCV
- Pillow
- Pyglet
- SkyAR processing module

## Repository structure

```text
SkyAR/
├── GUI_Anshul.py
├── GUI_Anshul.spec
├── OpenSans-SemiBold.ttf
├── SkyAR/
└── README.md
```

## Prerequisites

The GUI imports the following Python packages:

- `opencv-python`
- `Pillow`
- `pyglet`
- `customtkinter`

The SkyAR processing implementation and its own dependencies must also be available in the runtime. Dependency compatibility may depend on the Python and operating-system versions.

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/LousyCake/SkyAR.git
   cd SkyAR
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   macOS / Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install the GUI dependencies:

   ```bash
   python -m pip install opencv-python Pillow pyglet customtkinter
   ```

4. Install and configure the SkyAR processing dependency according to its upstream project documentation. The GUI imports `SkyAR` as a Python module; the repository's GUI wrapper alone is not the complete processing implementation.

## Launch

```bash
python GUI_Anshul.py
```

## Workflow

1. Select the source video.
2. Select a custom skybox image or video, or choose a preset.
3. Adjust the available visual parameters.
4. Choose an output file path.
5. Start processing and wait for the operation to complete.

Use media files that you own or are authorized to process.

## Implementation notes

The GUI collects configuration values and invokes the `SkyAR` processing interface in a background thread. The application is designed as a desktop wrapper around the underlying sky-replacement method.

The repository includes a PyInstaller specification file, but a packaged executable has not been documented here as a verified release artifact.

## License and attribution

See [LICENSE](./LICENSE) and the upstream SkyAR project documentation for license and attribution requirements.
