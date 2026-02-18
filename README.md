# BMI App

A Flutter application for calculating Body Mass Index (BMI) using **Cubit & Bloc**.

## Description

This app allows users to calculate their BMI by entering their height, weight, and gender.  
It uses **Cubit** for state management and **Dio** for API requests.

## Architecture & Widget Tree

This project uses **MVVM-inspired Bloc/Cubit pattern** for state management.  
The widget structure is organized as follows:

Main
└── MaterialApp
├── BmiFormScreen
│ └── Form inputs (Height, Weight, Gender)
│ └── Custom Widgets (e.g., GenderSelector, IncrementDecrementField)
│ └── Submit Button
└── BmiResultScreen
└── Display BMI Result
└── Recalculate Button

## Screenshots

![Bmi Form Screen](assets/screenshots/Screenshot-1.png)  
*onBoardingScreen - Welcome Screen.*

![Bmi Form Submit](assets/screenshots/Screenshot-2.png)  
*Form submission - User inputs height, weight, and gender.*

![Bmi Result Screen](assets/screenshots/Screenshot-3.png)  
*BmiResultScreen - Displays the calculated BMI result.*

## How to Run

Clone the repository by clicking the link below:

[Clone BMI App Repository](https://github.com/MohamedMahmoudLashin/bmi_app.git)

Then navigate to the project folder and get dependencies:

```bash
cd bmi_app
flutter pub get
flutter run