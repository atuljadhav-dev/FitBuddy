# ![FitBuddy Logo](https://github.com/atulj4723/FitBuddy/blob/main/public/images/intro.jpg)

**Your Personal Fitness Companion**

FitBuddy is a fitness and health tracking application designed to help users achieve their fitness goals. It provides personalized workout plans, diet recommendations, and progress tracking based on user input such as height, weight, age, gender, and fitness goals. The app also features an AI-powered chatbot to answer user queries and provide tailored advice.

---

## Features

### 1. **User Profile Management**

-   🧍‍♂️ Users can input their personal details such as height, weight, age, gender, and fitness goals.
-   📊 The app calculates BMI and suggests a fitness goal (e.g., Gain Weight, Lose Weight, Maintain Weight).

### 2. **AI-Powered Chatbot**

-   🤖 A chatbot powered by Gemini AI to answer user queries.
-   Handles questions related to user details, diet plans, workout routines, and general fitness advice.
-   Dynamically calls functions like `get_user_details`, `get_diet_details`, and `get_workout_details` for specific queries.

### 3. **Personalized Diet Plans**

-   🥗 Provides diet recommendations based on user input and health conditions.
-   Integrates with Gemini AI to generate tailored diet suggestions.

### 4. **Workout Recommendations**

-   🏋️ Suggests workout routines based on user fitness goals and health conditions.
-   Displays detailed workout instructions, target muscles, and required equipment.

### 5. **Progress Tracking**

-   📈 Tracks user progress over time, including weight, BMI, and fitness goals.
-   Allows users to update their details and view historical data.

### 6. **Interactive UI**

-   🖥️ A user-friendly interface with responsive design.
-   Features a chatbot interface for seamless interaction.

---

## Technologies Used

### **Frontend**

-   <img src="https://upload.wikimedia.org/wikipedia/commons/a/a7/React-icon.svg" width="30" height="30" /> **React.js**: For building the user interface.
-   **Recharts**: For visualizing data (e.g., BMI charts).
-   <img src="https://upload.wikimedia.org/wikipedia/commons/d/d5/CSS3_logo_and_wordmark.svg" width="30" height="30" /> **CSS**: For styling the application.

### **Backend**

-   <img src="https://upload.wikimedia.org/wikipedia/commons/3/37/Firebase_Logo.svg" width="30" height="30" /> **Firebase Realtime Database**: For storing user data.
-   <img src="https://upload.wikimedia.org/wikipedia/commons/3/37/Firebase_Logo.svg" width="30" height="30" /> **Firebase Authentication**: For user authentication and account management.

### **AI Integration**

-   <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcThr7qrIazsvZwJuw-uZCtLzIjaAyVW_ZrlEQ&s" width="30" height="30" /> **Gemini AI**: For generating personalized responses and recommendations.

---

## Installation

### Prerequisites

-   <img src="https://upload.wikimedia.org/wikipedia/commons/d/d9/Node.js_logo.svg" width="50" height="30" /> **Node.js** and npm installed on your system.
-   A Firebase project set up with Realtime Database and Authentication enabled.
-   A Gemini AI API key.

### Steps

1. Clone the repository:

    ```bash
    git clone https://github.com/your-username/FitBuddy.git
    cd FitBuddy
    ```

2. Install dependencies:

    ```bash
    npm install
    ```

3. Create a `.env` file in the root directory and add the following:

    ```env
    REACT_APP_FIREBASE_API_KEY=your_firebase_api_key
    REACT_APP_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
    REACT_APP_FIREBASE_DATABASE_URL=your_firebase_database_url
    REACT_APP_FIREBASE_PROJECT_ID=your_firebase_project_id
    REACT_APP_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
    REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
    REACT_APP_FIREBASE_APP_ID=your_firebase_app_id
    REACT_APP_GOOGLE_API_KEY=your_gemini_ai_api_key
    ```

4. Start the development server:

    ```bash
    npm start
    ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Usage

1. **Sign Up**:

    - Create an account using your email and password.
    - Fill in your personal details (height, weight, age, gender, etc.).

2. **Explore Features**:

    - Use the chatbot to ask questions about your fitness, diet, or workouts.
    - View personalized diet and workout recommendations.

3. **Track Progress**:
    - Update your details regularly to track your progress.
    - Use the BMI chart and other visualizations to monitor your fitness journey.

---

## Project Structure

```
FitBuddy/
├── src/
│   ├── ai/                # AI integration (Gemini AI)
│   │   ├── ChatGptDiet.js
│   │   ├── ChatGptWorkOut.js
|   ├── Bot/
|   |   ├──Bot.jsx         # AI integration (Gemini AI) for chat.
|   |   ├──tools.jsx       # Declared functions
│   ├── components/        # Reusable components (e.g., BMI chart, chatbot)
│   ├── data/              # Static data (e.g., diet and workout data)
│   ├── pages/             # Main pages (e.g., Home, SignUp, Data)
│   ├── App.js             # Main application file
│   ├── Firebase.js        # Firebase configuration
│   ├── index.js           # Entry point
├── public/                # Static assets
├── .env                   # Environment variables
├── package.json           # Project dependencies
```

---

## Features in Detail

### **1. AI-Powered Chatbot**

-   The chatbot can answer questions like:
    -   "What is my BMI?"
    -   "Tell me about oats."
    -   "What is bench press?"
-   Uses Gemini AI for general queries and fallback responses.

### **2. Personalized Diet Plans**

-   Recommends diets based on user input and health conditions.
-   Displays detailed nutritional information for each diet item.

### **3. Workout Recommendations**

-   Suggests workouts tailored to user goals (e.g., weight loss, muscle gain).
-   Provides step-by-step instructions for each workout.

---

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository.
2. Create a new branch:
    ```bash
    git checkout -b feature-name
    ```
3. Commit your changes:
    ```bash
    git commit -m "Add feature-name"
    ```
4. Push to the branch:
    ```bash
    git push origin feature-name
    ```
5. Open a pull request.

---

## Contact

For any questions or feedback, feel free to reach out:

-   **Email**: atulj9537@gmail.com
-   **GitHub**: [atulj4723](https://github.com/atulj4723)
