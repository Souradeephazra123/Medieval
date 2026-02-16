# Personalized Medication Adherence Assistant

This project is a Streamlit web app that uses a custom Hugging Face model to generate personalized medication schedules and advice for chronic disease management.

## Features
- User-friendly web interface with Streamlit
- Secure Hugging Face API key management using dotenv
- Utilizes a custom LLM hosted on Hugging Face Hub
- Generates personalized medication schedules and advice based on user input

## Setup Instructions

### 1. Clone the Repository
Clone this project to your local machine:
```bash
git clone <your-repo-url>
cd Medieval
```

### 2. Create and Activate a Virtual Environment (Recommended)
```bash
python -m venv .venv
# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Set Up Hugging Face API Key
1. Go to https://huggingface.co/settings/tokens and create a new access token (read access is sufficient).
2. Create a `.env` file in the project root with the following content:
   ```env
   HUGGINGFACEHUB_API_TOKEN=your_huggingface_token_here
   ```

### 5. Run the Streamlit App
```bash
streamlit run apps.py
```

The app will open in your browser. Enter your medication details and click "Generate Schedule & Advice" to get personalized recommendations.

## Notes
- The first run may take a few minutes as the model is downloaded from Hugging Face Hub.
- Ensure your system has enough RAM and, if possible, a GPU for faster inference.
- For any issues with model loading, check your Hugging Face token and internet connection.

## File Structure
- `apps.py` — Main Streamlit app
- `requirements.txt` — Python dependencies
- `.env` — (Not committed) Your Hugging Face API key

## License
This project is for educational and research purposes. Please consult your healthcare provider before making any medical decisions.








# End of Day Report - February 16, 2026

## 📝 Today's Summary
Today, I successfully completed the integration of **Gemini-powered Generative AI** for automated product design. The feature is now fully implemented across the backend and frontend, and is currently undergoing internal testing and refinement.

✅ Accomplishments

### 🎨 Frontend: AI Design Flow
- **"Create Design" Button**: Added a new interactive button in the product customization section.
- **Dynamic Context Collection**: The frontend now captures product title, description, material, and user-provided "matter" to feed into the AI prompt.
- **Real-time Feedback**: Implemented loading states and inline display of the generated design once the AI call completes.

### ⚙️ Backend: Gemini & LangChain Integration
- **API Endpoint Implementation**: Created the `/auth/getDesign/` endpoint to handle design generation requests.
- **AI Model Upgrade**: Integrated `langchain-google-genai` to leverage Google's Gemini models for high-quality design conceptualization.
- **Advanced Prompt Engineering**: Developed a robust system prompt that acts as a "Professional Graphic Designer" to ensure high-quality outputs.
- **Automated Media Storage**: Implemented logic to automatically save AI-generated designs into the `media/generated_designs/` folder for persistence and future reference.

### 🏗️ Technical Progress
- Successfully established the core end-to-end flow from user input to image generation and local storage.
- Fixed dependency issues and configured necessary serializers for reliable data handling.

## 🚧 Status: Testing & Refining
- The feature implementation is **100% complete**.
- Current focus is on testing the quality of generated designs across different product categories (e.g., Visiting Cards, Envelopes).
- Verifying error handling for API timeouts and invalid inputs.

## 📂 Files Impacted/Created
- `backend/leepi/views.py`: Gemini integration and storage logic.
- `backend/leepi/urls.py`: New `/auth/getDesign/` endpoint.
- `backend/leepi/serializers.py`: Data structure for AI requests.
- `frontend/src/components/Product/ProductDetails.tsx`: AI design trigger and display UI.
- `reports/EOD_Report_2026_02_16.md`: Progress report.

## 🔮 Future Implementation Plans
To ensure sustainability and fair usage, the following features are planned for future updates:
1. **User Authentication Enforcement**: Moving towards a strictly "Signed-in only" access for AI design tools.
2. **Usage Quotas**: Implementing a daily limit of **3 designs per user per day**.
3. **Credit System**: Introducing a "Add Credits" flow for users who require more than the daily allowance.
4. **Historical Archive**: Allowing users to view and re-download their previous AI-generated designs from their profile.


