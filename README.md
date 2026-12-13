# AI Voice Generation Agent
### Automated Text-to-Speech Generation Using n8n & ElevenLabs

An AI-powered voice generation automation system that transforms text into natural-sounding speech using the ElevenLabs Text-to-Speech API. Built with n8n workflow automation, the system streamlines the complete process of receiving text input, generating audio, and delivering a downloadable audio file.

---

## Project Overview

The AI Voice Generation Agent demonstrates the integration of AI-powered speech synthesis with workflow automation.

By combining n8n Webhooks, HTTP Request nodes, and the ElevenLabs API, the application automates text-to-speech conversion without requiring manual voice recording or audio processing.

The workflow receives text input, processes the request, communicates with the speech generation API, and returns the generated audio output.

## Key Features

- **Automated Speech Generation:** Converts text into natural-sounding speech.
- **ElevenLabs API Integration:** Leverages AI-powered Text-to-Speech capabilities.
- **Webhook-Based Execution:** Accepts input and initiates the automation workflow.
- **API Communication:** Integrates external services through HTTP requests.
- **Audio Output Processing:** Handles the generated audio response.
- **Downloadable Output:** Makes the generated audio available as a downloadable file.
- **Workflow Automation:** Connects multiple processing steps into a single automated pipeline.

## Technology Stack

| Technology | Implementation |
|---|---|
| n8n | Workflow orchestration and automation |
| ElevenLabs | AI Text-to-Speech generation |
| REST API | External service integration |
| HTTP Request | API communication |
| Webhook | Input handling and workflow triggering |
| JSON | Structured data exchange |

## System Architecture

```text
       TEXT INPUT
            |
            v
      WEBHOOK TRIGGER
            |
            v
      INPUT PROCESSING
            |
            v
       HTTP REQUEST
            |
            v
      ELEVENLABS API
            |
            v
     SPEECH SYNTHESIS
            |
            v
      AUDIO RESPONSE
            |
            v
      AUDIO DOWNLOAD
```

## Workflow Execution

1. **Input Reception** – Receives text through the configured webhook.
2. **Request Processing** – Prepares the input for speech synthesis.
3. **API Integration** – Sends the request to the ElevenLabs API.
4. **Speech Generation** – Converts the submitted text into audio.
5. **Response Handling** – Processes the generated audio response.
6. **Audio Delivery** – Makes the resulting audio file available for download.

### Prerequisites

- An active n8n instance.
- An ElevenLabs account.
- An ElevenLabs API key.
- A configured voice ID.
- 
** Configure API credentials**

- Generate an API key from ElevenLabs.
- Configure API authentication securely in n8n.
- Set the required voice ID.
- Verify the HTTP Request node configuration.

## Applications

- Automated voiceovers and narration.
- Educational audio content generation.
- Text-to-speech automation.
- AI-powered content creation.
- Accessibility-focused audio applications.

## Skills Demonstrated

- Workflow Automation
- AI API Integration
- REST API Communication
- Webhook Configuration
- HTTP Request Handling
- JSON Data Processing
- Audio Response Handling

## Security Considerations

API keys, authentication tokens, and private webhook URLs must be stored securely. Never commit sensitive credentials or private configuration details to a public repository.

## Future Enhancements

- Multiple voice selection.
- Language and voice customization.
- User-friendly web interface.
- Batch text-to-audio processing.
- Automated audio file management.
