import 'package:flutter/material.dart';

void main() {
runApp(const CoffeeApp());
}

class CoffeeApp extends StatelessWidget {
const CoffeeApp({super.key});

@override
Widget build(BuildContext context) {
return MaterialApp(
debugShowCheckedModeBanner: false,
title: 'Coffee App',
theme: ThemeData(
fontFamily: 'Poppins',
),
home: const OnboardingPage(),
);
}
}

class OnboardingPage extends StatelessWidget {
const OnboardingPage({super.key});

@override
Widget build(BuildContext context) {
return Scaffold(
backgroundColor: const Color(0xFF5A2D1D),
body: SafeArea(
child: Padding(
padding: const EdgeInsets.symmetric(horizontal: 25),
child: Column(
mainAxisAlignment: MainAxisAlignment.spaceBetween,
children: [

              const SizedBox(height: 20),

              /// IMAGE COFFEE
              Image.asset(
                "assets/coffee.png",
                height: 300,
                fit: BoxFit.contain,
              ),

              /// TEXT SECTION
              Column(
                children: const [
                  Text(
                    "Time for a coffee break....",
                    textAlign: TextAlign.center,
                    style: TextStyle(
                      color: Colors.white,
                      fontSize: 26,
                      fontWeight: FontWeight.bold,
                    ),
                  ),

                  SizedBox(height: 15),

                  Text(
                    "Your daily dose of fresh brew delivered to your doorstep. Start your coffee journey now!",
                    textAlign: TextAlign.center,
                    style: TextStyle(
                      color: Colors.white70,
                      fontSize: 15,
                    ),
                  ),
                ],
              ),

              /// DOT INDICATOR
              Row(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  dot(true),
                  dot(false),
                  dot(false),
                ],
              ),

              /// BUTTON
              Padding(
                padding: const EdgeInsets.only(bottom: 30),
                child: SizedBox(
                  width: double.infinity,
                  height: 55,
                  child: ElevatedButton(
                    style: ElevatedButton.styleFrom(
                      backgroundColor: const Color(0xFFFF9F1C),
                      shape: RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(30),
                      ),
                    ),
                    onPressed: () {},
                    child: const Text(
                      "Get Started",
                      style: TextStyle(
                        fontSize: 18,
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                  ),
                ),
              )
            ],
          ),
        ),
      ),
    );
}

/// DOT WIDGET
static Widget dot(bool active) {
return Container(
margin: const EdgeInsets.symmetric(horizontal: 4),
width: active ? 18 : 8,
height: 8,
decoration: BoxDecoration(
color: active ? Colors.white : Colors.white38,
borderRadius: BorderRadius.circular(10),
),
);
}
}