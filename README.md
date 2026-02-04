# Smile Ai Production

**Smile Ai Production** is a cutting-edge web application that leverages the power of Google's Gemini models to transform simple text into stunning, cinematic 3D motion typography videos. 

## Overview

This application demonstrates the advanced capabilities of the Gemini 3 and Veo models. It utilizes a two-step generation process:
1.  **Text-to-Image**: Uses `gemini-3-pro-image-preview` to design high-quality, artistic 3D typography based on user input and style parameters.
2.  **Image-to-Video**: Uses `veo-3.1-fast-generate-preview` to animate the generated image, creating a "reveal" effect where the text materializes from darkness or its environment.

## Features

-   **Cinematic Text Generation**: Create professional-grade 3D text designs.
-   **Automated Animation**: Instantly turn static text designs into 720p motion videos.
-   **Art Direction**:
    -   **AI Suggestions**: Let the AI suggest creative art styles for your text.
    -   **Custom Prompts**: Define your own material, lighting, and environmental effects.
    -   **Reference Images**: Upload your own images to influence the texture and style of the output.
-   **Typography Control**: customize font styles (e.g., Neon Cyber, Liquid Metal, Elegant Serif).
-   **Export Options**: Download your creations as high-quality MP4 videos or optimized GIFs.

## Tech Stack

-   **Frontend**: React 19, TypeScript, Tailwind CSS
-   **AI Models**: 
    -   `gemini-3-pro-image-preview` (Image Generation)
    -   `veo-3.1-fast-generate-preview` (Video Generation)
    -   `gemini-3-flash-preview` (Text/Style Suggestions)
-   **SDK**: `@google/genai`
-   **Icons**: Lucide React

## Getting Started

### Prerequisites

To use the video generation features (Veo models), you must have a Google Cloud Project with billing enabled.

### Installation

1.  Clone the repository.
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Set up your API Key:
    -   This app uses the Google GenAI SDK. 
    -   If running locally, ensure your environment is configured to provide `process.env.API_KEY` or use the in-app key selection dialog if integrated with Google AI Studio.

### Usage

1.  **Enter Text**: Type the word or phrase you want to animate (max 40 chars).
2.  **Choose Style**: 
    -   Click "Suggest" for AI-powered ideas.
    -   Type a custom description (e.g., "Made of melting gold").
3.  **Refine**:
    -   Select a typography style.
    -   (Optional) Upload a reference image for style transfer.
4.  **Generate**: Click Generate and watch your text come to life.

## License

Copyright © Smile Ai Production. Created by @GeokenAI.
