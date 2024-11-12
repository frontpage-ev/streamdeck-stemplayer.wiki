# Overview

"Stem Player for Stream Deck" is a specially developed software aimed at controlling music stems (individual parts of a music track, like bass, drums, vocals, etc.) through the popular Stream Deck interface. This integration allows users to control, mix, and manipulate elements of a song in real time.

![zqm99x0aod.png](https://wiki.frontpage.gg/software/zqm99x0aod.png)

## Download

To fully use your Stem Player, you need two software packages. Here are the steps you should follow:

1. **Stem Player Software:**

- **What it is**: An application that allows you to load and play sounds.
- **How to install it**:
  1. Click on this [link to download the Stem Player](https://github.com/frontpage-ev/streamdeck-stemplayer/releases)
  2. Open the downloaded file and follow the installation instructions.

2. **Stream Deck Plugin:**

- **What it is**: An interface between your Stream Deck and the Stem Player.
- **How to install it**:
  1. Here is the [link to download the Stream Deck plugin](https://github.com/frontpage-ev/streamdeck-stemplayer-plugin/releases)
  2. Run the downloaded file and follow the setup and configuration instructions.

> Make sure to install both components to use all features of your Stem Player.
{.is-info}

# Setup and Configuration

## Managing Tracks

1. **Program Start**: Once the program starts, it automatically reads the `%APPDATA%\.streamdeck-stemplayer\tracks` folder.

2. **Folder Structure and Hierarchy**:
    - **Stem Group Folders**: Each top-level folder in the `tracks` directory is treated as a separate stem group.
    - **Stem Files**: Within a stem group folder, audio files represent the individual stems.
        - **Important**: All audio files within the same stem group must have the same length.

3. **Example Structure**:
    ```
    %APPDATA%\.streamdeck-stemplayer\tracks
        ├─ ES_Another Sunny Day
        │    ├─ ES_Another Sunny Day STEMS BASS.wav
        │    ├─ ES_Another Sunny Day STEMS DRUMS.wav
        │    ├─ ES_Another Sunny Day STEMS INSTRUMENTS.wav
        │    ├─ ES_Another Sunny Day STEMS MELODY.wav
        │    └─ ES_Another Sunny Day.wav
        └─ Mario
             └─ Super_Mario_Party___Main_Theme___Music.wav
    ```

    In this example:
    - `ES_Another Sunny Day` and `Mario` are stem groups.
    - The `.wav` files in `ES_Another Sunny Day` represent the individual stems of this group.
    
## Adding Stems in Stream Deck

Within Stream Deck, you can set up your stem as a button. Simply choose your stem in step 3, which will play when you press the button.

> **IMPORTANT**: If you rename your **stem group folder** or **stem file**, the Stream Deck button will lose its link and become invalid.
{.is-danger}

![streamdeck_7irrkznlte.png](https://wiki.frontpage.gg/software/streamdeck_7irrkznlte.png)

## Setting Master Volume

The Stem Player currently does not support native adjustment of the master volume. Therefore, volume must be adjusted through the Volume Mixer in Windows.

> This affects the audio track of the **Application Audio Capture (BETA)** source in OBS Studio.
{.is-warning}

![applicationframehost_iavt6yp8ho.png](https://wiki.frontpage.gg/software/applicationframehost_iavt6yp8ho.png)

## Integrating Master Sound in OBS Studio

The master sound can be added as a separate audio track in OBS via **Application Audio Capture (BETA)**.

![obs64_jz7eh10pfd.png](https://wiki.frontpage.gg/software/obs64_jz7eh10pfd.png)