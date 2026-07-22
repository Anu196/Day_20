# Day_20
AI Blog Generator  is a Python application that generates professional blog articles from user-provided topics using the Google Gemini API. It securely loads API keys from a `.env` file, supports automatic model fallback, saves output to `output.txt`, and includes error handling for API quota limits and service availability.


### AI Blog Generator – 

**Project:** AI Blog Generator using Google Gemini API

**Statement:**

Developed an AI-powered Blog Generator in Python that automatically creates well-structured blog articles from a user-provided topic using the Google Gemini API. The application reads the Gemini API key from a `.env` file, sends the user's topic to the AI model, generates a professional blog post, and saves the output to a text file (`output.txt`). The project also includes automatic model fallback to ensure reliability if one model is unavailable.

During testing, the application successfully accepted user input and attempted to generate the blog. However, the primary Gemini model exceeded its quota, and the fallback model returned a **503 Service Unavailable** error due to high server demand. This indicates that the application logic and API integration are functioning correctly, but the request could not be completed because of temporary API service limitations rather than code errors.

**Features:**

* Generates AI-powered blog articles from any topic.
* Uses Google Gemini API for content generation.
* Reads API key securely from a `.env` file.
* Automatically falls back to alternative Gemini models if one fails.
* Saves generated blogs to `output.txt`.
* Simple command-line interface for user interaction.
* Error handling for API quota limits and service unavailability.

**Current Status:**
The project is fully implemented and configured correctly. The remaining issue is temporary Gemini API quota exhaustion or server overload, which can be resolved by waiting, using a different Gemini model, or switching to another API key.
