# FitBuddy — Your Personal Fitness Companion

FitBuddy is a React-based fitness and health tracking application that helps users organize their fitness journey. Users can create an account, enter personal and health details, receive AI-assisted diet and workout recommendations, track nutrition-related activity, and ask a fitness chatbot questions about diet and exercise.

## Features

- **User Authentication:** Sign up and log in using Firebase Authentication.
- **Personal Fitness Profile:** Save age, height, weight, gender, dietary preference, health conditions, and fitness goals.
- **BMI Calculation:** Calculate BMI based on height and weight and suggest a fitness goal — gain weight, lose weight, or maintain weight.
- **AI-Powered Diet Recommendations:** Use Google Gemini AI to filter diet options based on user profile, dietary preferences, health conditions, and fitness goals.
- **AI-Powered Workout Recommendations:** Generate personalized exercise recommendations based on the user's profile, health conditions, and fitness goals.
- **Diet Plans:** Explore recommended food items and view their nutritional information.
- **Workout Plans:** Browse recommended exercises and view workout details.
- **Fitness Activity Dashboard:** Monitor BMI and calorie-related information through visualizations.
- **Daily Workout Schedule:** View workout recommendations organized according to the current day.
- **AI Fitness Chatbot:** Ask questions about fitness, diet, and workouts. The chatbot can retrieve relevant diet and exercise information using application tools.
- **Profile Management:** View and update personal fitness information.

> **Disclaimer:** AI-generated diet and workout recommendations are for informational purposes only and should not replace professional medical advice. Users with existing health conditions should consult a qualified healthcare professional before making significant lifestyle changes.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js 19, JavaScript, CSS |
| Routing | React Router |
| Authentication | Firebase Authentication |
| Database | Firebase Realtime Database |
| AI Integration | Google Gemini API |
| Data Visualization | Recharts |
| UI Libraries | Font Awesome, React Toastify |

## Application Workflow

1. **Create an Account:** Register or log in using Firebase Authentication.
2. **Complete Your Profile:** Enter personal details such as age, height, weight, gender, dietary preference, and health conditions.
3. **Calculate Fitness Goal:** The application calculates BMI and suggests a suitable fitness goal.
4. **Generate Recommendations:** Gemini AI filters the available diet and workout data according to the user's profile.
5. **Save User Data:** Store profile information and selected recommendations in Firebase Realtime Database.
6. **Explore Fitness Features:** Access diet plans, workout recommendations, daily schedules, fitness activity tracking, and the AI chatbot.

## Getting Started

### Prerequisites

Make sure you have the following installed or configured:

- Node.js
- npm
- A Firebase project
- Firebase Authentication with Email/Password enabled
- Firebase Realtime Database
- A Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/atuljadhav-dev/FitBuddy.git
cd FitBuddy
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory and add your Firebase and Gemini API credentials.

```env
# Firebase Configuration
REACT_APP_API_KEY=your_firebase_api_key
REACT_APP_AUTH_DOMAIN=your_firebase_auth_domain
REACT_APP_databaseURL=your_firebase_realtime_database_url
REACT_APP_PROJECT_ID=your_firebase_project_id
REACT_APP_STORAGE_BUCKET=your_firebase_storage_bucket
REACT_APP_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
REACT_APP_APP_ID=your_firebase_app_id
REACT_APP_MEASUREMENT_ID=your_firebase_measurement_id

# Google Gemini API
REACT_APP_GOOGLE_API_KEY=your_gemini_api_key
```

Replace the placeholder values with your actual Firebase project configuration and Gemini API key.

**Security Note:** Create React App exposes `REACT_APP_*` environment variables in the browser bundle. This means the Gemini API key used by the current frontend implementation should not be considered secret. For production, move Gemini API requests to a backend service, implement authentication and rate limiting, and apply appropriate API key restrictions. Never commit your actual `.env` file.

### 4. Run the Application

```bash
npm start
```

Open your browser and visit:

```text
http://localhost:3000
```

### 5. Create a Production Build

```bash
npm run build
```

## Project Structure

```text
FitBuddy/
│
├── public/                     # Static assets
│
├── src/
│   ├── ai/
│   │   ├── GeminiDiet.js       # AI-based diet filtering
│   │   └── GeminiWorkOut.js    # AI-based workout filtering
│   │
│   ├── Bot/
│   │   ├── Bot.jsx             # AI fitness chatbot
│   │   └── tools.jsx           # Chatbot tools and data lookup
│   │
│   ├── components/             # Reusable UI components
│   │
│   ├── data/
│   │   ├── DietData.js         # Diet information
│   │   └── WorkoutData.js      # Workout information
│   │
│   ├── pages/                  # Application pages
│   │
│   ├── App.js                  # Main application and routing
│   ├── App.css                 # Application styles
│   ├── DataContext.jsx         # Shared application state
│   ├── Firebase.jsx            # Firebase configuration
│   └── index.js                # Application entry point
│
├── .env                        # Environment variables
├── package.json
└── README.md
```

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Starts the development server |
| `npm test` | Runs the test suite |
| `npm run build` | Creates an optimized production build |
| `npm run eject` | Ejects the Create React App configuration |

## Configuration Notes

- Enable Firebase Authentication and Realtime Database in your Firebase project.
- Configure Firebase database security rules to ensure users can access only authorized data.
- User profile and recommendation data are stored under the authenticated user's database key.
- Gemini AI functions expect JSON array responses and parse them before saving recommendations.
- The chatbot includes tools to retrieve diet details, workout details, and the current time.

## Contributing

Contributions, suggestions, and improvements are welcome!

1. Fork this repository.
2. Create a new branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "Add your feature"
   ```

4. Push your branch:

   ```bash
   git push origin feature/your-feature
   ```

5. Open a Pull Request with a description of your changes.

## Author

**Atul Jadhav**

- GitHub: [@atuljadhav-dev](https://github.com/atuljadhav-dev)
- Portfolio: [atuljadhav.dev](https://atuljadhav.dev)

---

If you find this project useful, consider giving the repository a ⭐ on GitHub!