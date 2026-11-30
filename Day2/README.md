# 💪 FitLife AI – Personal Fitness and Diet Planner

An AI-powered personal fitness and diet planning assistant that generates personalized workout routines and affordable diet plans based on users' fitness goals, body measurements, food preferences, and daily budgets.

## 📌 Problem Statement

Many people struggle to maintain consistent fitness routines and follow healthy diets because of limited knowledge, expensive food choices, and a lack of personalized guidance.

FitLife AI addresses this problem by providing AI-powered fitness recommendations and budget-friendly diet plans tailored to individual needs.

## 💡 Solution

FitLife AI uses Large Language Models (LLMs) through the Groq API to generate personalized fitness and nutrition recommendations.

Users can enter their personal details, fitness goals, food preferences, and daily budgets to receive customized workout schedules and diet plans.

## ✨ Features

- **Personalized Workout Plans:** Generates weekly workout routines based on fitness goals and available workout days.
- **AI Diet Planner:** Creates affordable and personalized Indian diet plans.
- **BMI Calculator:** Calculates Body Mass Index using height and weight.
- **Protein Calculator:** Estimates daily protein requirements based on fitness goals.
- **Budget-Friendly Nutrition:** Recommends affordable food options based on daily budgets.
- **Food Preferences:** Supports vegetarian and non-vegetarian diet plans.
- **Fitness Goal Selection:** Supports weight loss, muscle gain, and weight maintenance.
- **AI Chatbot:** Allows users to ask fitness and nutrition-related questions.
- **Conversation Memory:** Maintains recent conversation history for personalized interactions.
- **Safety Guidelines:** Avoids extreme diets and unsafe fitness recommendations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Groq API | AI model integration |
| LangChain Groq | LLM integration |
| GPT-OSS-120B | AI-powered recommendations |
| GPT-OSS-20B | Conversational chatbot |
| Prompt Guard | Input safety classification |
| Google Colab | Development and execution |

## 🏗️ Project Architecture

```text
              USER INPUT
                  |
                  v
       PERSONAL FITNESS DETAILS
                  |
                  v
             FITLIFE AI
                  |
          +-------+-------+
          |               |
          v               v
     BMI Calculator   Diet Planner
          |               |
          v               v
    Protein Calculator  Food Budget
          |               |
          +-------+-------+
                  |
                  v
           GROQ LLM API
                  |
                  v
       PERSONALIZED OUTPUT
                  |
          +-------+-------+
          |               |
          v               v
      Workout Plan     Diet Plan
          |               |
          +-------+-------+
                  |
                  v
          FITNESS GUIDANCE
```

## 📋 User Information Required

The chatbot collects the following information:

1. Name
2. Age
3. Height
4. Weight
5. Gender (optional)
6. Fitness goal
7. Food preference
8. Daily food budget
9. Workout preference (Gym/Home)
10. Workout days per week
11. Injuries or exercise restrictions

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/FitLife-AI.git
```

### Step 2: Navigate to the Project

```bash
cd FitLife-AI
```

### Step 3: Install Required Libraries

```bash
pip install langchain-groq groq
```

### Step 4: Configure Groq API Key

1. Visit https://console.groq.com/
2. Create an account.
3. Generate your Groq API key.
4. Store the API key securely.

For Google Colab:

- Open the Secrets section.
- Add a secret named `GROQ_API_KEY`.
- Paste your API key as its value.
- Enable notebook access to the secret.

### Step 5: Run the Project

Open the project notebook in Google Colab and execute the cells in order.

## 💬 Example Usage

**User Input:**

```text
My age is 19.
My weight is 80 kg.
My height is 5 feet 6 inches.
My goal is fat loss and muscle gain.
I eat non-vegetarian food.
My daily food budget is 150 rupees.
I go to the gym 6 days a week.
```

**Expected AI Output:**

- Personalized fitness profile
- BMI calculation
- Estimated calorie requirements
- Daily protein target
- Six-day workout schedule
- Affordable seven-day diet plan
- Food quantities and nutritional estimates
- Budget-friendly food alternatives

## 📂 Project Structure

```text
FitLife-AI/
│
├── FitLife_AI.ipynb
│
├── README.md
│
├── requirements.txt
│
└── .gitignore
```

## 🔮 Future Enhancements

- Develop a Streamlit or React-based user interface.
- Add user registration and login.
- Integrate a database to store fitness profiles.
- Add daily calorie and protein tracking.
- Implement weight progress visualization.
- Add food recognition using image processing.
- Integrate a workout progress tracker.
- Add personalized notifications and reminders.
- Include regional Indian diet recommendations.
- Develop a mobile-friendly application.

## 🔐 Security

- Store API keys using environment variables or Colab Secrets.
- Never upload API keys to GitHub.
- Use input validation and appropriate safety checks.
- Avoid storing sensitive user information unnecessarily.

## ⚠️ Disclaimer

FitLife AI provides general fitness and nutrition information for educational and informational purposes only.

It is not a substitute for professional medical advice, diagnosis, or treatment. Users with medical conditions, injuries, or special dietary requirements should consult qualified healthcare professionals before following a fitness or diet plan.

## 🎯 Project Objective

The main objective of FitLife AI is to make personalized fitness guidance accessible, affordable, and easy to understand for everyone through Artificial Intelligence.

## 👨‍💻 Author

**Developed as an AI-based project.**

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub!

---

**FitLife AI – Your Fitness Journey, Powered by AI!** 💪