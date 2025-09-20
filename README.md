<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally and deploy it to the web.

View your app in AI Studio: https://ai.studio/apps/bundled/react-example

## Run Locally

**Prerequisites:**  Node.js

1.  **Install dependencies:**
    ```sh
    npm install
    ```
2.  **Set up Environment Variables:**
    Create a file named `.env` in the root of your project and add your secret keys. You can get these from Google AI Studio and your Supabase project dashboard.

    ```
    VITE_GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
    VITE_SUPABASE_URL="YOUR_SUPABASE_PROJECT_URL"
    VITE_SUPABASE_KEY="YOUR_SUPABASE_ANON_PUBLIC_KEY"
    ```
3.  **Run the app:**
    ```sh
    npm run dev
    ```
