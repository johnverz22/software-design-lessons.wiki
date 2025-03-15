## **1️⃣ Understanding Screen Navigation**  

### **What is Screen Navigation?**  
In a mobile app, navigation refers to moving between different screens (pages). Each screen is a widget in Flutter, and users interact with them through buttons, gestures, or menu items.  

### Video sources:
Watch the following videos for optional guides.
- [Flutter Tutorial - How To Navigate to New Screen and Back](https://www.youtube.com/watch?v=yuGaEsLRB38)
- [Navigation and routing with Flutter - Navigator, Parameters, Named Routes](https://www.youtube.com/watch?v=VomfsVfghCQ)

### **Why is Navigation Important?**  
- Allows users to explore different sections of an app.  
- Helps structure an app by separating UI into logical screens.  
- Makes apps user-friendly and interactive.  

---

## **2️⃣ Types of Navigation in Flutter**  

### **1. Push Navigation (Moving to a New Screen)**  
This method **adds** a new screen on top of the current one. The previous screen remains in memory, allowing the user to return later.  

Example: Clicking a button to open a new page.  

### **2. Pop Navigation (Going Back to the Previous Screen)**  
This method **removes** the current screen from the stack and takes the user back to the previous one.  

Example: Clicking a back button to return to the home page.  

### **3. Named Routes (Organized Navigation for Large Apps)**  
Instead of defining navigation manually in each widget, we can **predefine routes** in `MaterialApp`, making navigation cleaner and easier to manage.  

### **4. Passing Data Between Screens**  
Sometimes, we need to send **information** (like a username or selected item) from one screen to another. This can be done using constructor arguments.  

---

## **3️⃣ Setting Up Navigation in Flutter**  

### **Project Structure**  
```
/lib
 ├── main.dart
 ├── screens/
 │    ├── home_screen.dart
 │    ├── details_screen.dart
```

---

## **4️⃣ Basic Navigation Implementation**  

### **Step 1: Setting Up `main.dart`**  
This file initializes the app and defines the first screen.  
```dart
import 'package:flutter/material.dart';
import 'screens/home_screen.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Navigation Demo',
      theme: ThemeData(primarySwatch: Colors.blue),
      home: const HomeScreen(),
    );
  }
}
```
- **MaterialApp** is the root of the Flutter application.  
- **home: HomeScreen()** sets the first screen of the app.  

---

### **Step 2: Create the Home Screen (`home_screen.dart`)**  
This screen has a button that navigates to the details screen.  
```dart
import 'package:flutter/material.dart';
import 'details_screen.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Home Screen')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            Navigator.push(
              context,
              MaterialPageRoute(builder: (context) => const DetailsScreen()),
            );
          },
          child: const Text('Go to Details Screen'),
        ),
      ),
    );
  }
}
```
- **Navigator.push()** moves to `DetailsScreen`.  
- **MaterialPageRoute()** creates a smooth transition effect.  

---

### **Step 3: Create the Details Screen (`details_screen.dart`)**  
This screen has a button to return to the home screen.  
```dart
import 'package:flutter/material.dart';

class DetailsScreen extends StatelessWidget {
  const DetailsScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Details Screen')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            Navigator.pop(context);
          },
          child: const Text('Go Back'),
        ),
      ),
    );
  }
}
```
- **Navigator.pop()** removes the current screen and returns to the previous one.  

---

## **5️⃣ Using Named Routes for Better Structure**  

### **Step 1: Define Named Routes in `main.dart`**  
```dart
import 'package:flutter/material.dart';
import 'screens/home_screen.dart';
import 'screens/details_screen.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Navigation Demo',
      theme: ThemeData(primarySwatch: Colors.blue),
      initialRoute: '/',
      routes: {
        '/': (context) => const HomeScreen(),
        '/details': (context) => const DetailsScreen(),
      },
    );
  }
}
```
- **routes: {...}** predefines all possible screens.  
- **Navigator.pushNamed(context, '/details');** simplifies navigation.  

---

## **6️⃣ Passing Data Between Screens**  

### **Step 1: Sending Data from Home to Details Screen**  
```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => DetailsScreen(data: 'Hello from Home!'),
  ),
);
```

### **Step 2: Receiving Data in `DetailsScreen`**  
```dart
import 'package:flutter/material.dart';

class DetailsScreen extends StatelessWidget {
  final String data;

  const DetailsScreen({super.key, required this.data});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Details Screen')),
      body: Center(
        child: Text(data, style: const TextStyle(fontSize: 20)),
      ),
    );
  }
}
```
- The **data** is passed as a parameter.  
- The **Text widget** displays the received value.  

---

## **7️⃣ Practical Project: Profile Navigator App**  

### **Objective:**  
- Users can **tap a name** from a list to view their profile details.  

### **Project Structure:**  
```
/lib
 ├── main.dart
 ├── screens/
 │    ├── profile_list_screen.dart
 │    ├── profile_details_screen.dart
```

### **Step 1: `ProfileListScreen` (List of Profiles)**  
```dart
import 'package:flutter/material.dart';
import 'profile_details_screen.dart';

class ProfileListScreen extends StatelessWidget {
  const ProfileListScreen({super.key});

  final List<String> profiles = const ['Alice', 'Bob', 'Charlie'];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Profiles')),
      body: ListView.builder(
        itemCount: profiles.length,
        itemBuilder: (context, index) {
          return ListTile(
            title: Text(profiles[index]),
            onTap: () {
              Navigator.push(
                context,
                MaterialPageRoute(
                  builder: (context) =>
                      ProfileDetailsScreen(name: profiles[index]),
                ),
              );
            },
          );
        },
      ),
    );
  }
}
```

### **Step 2: `ProfileDetailsScreen` (Details of Selected Profile)**  
```dart
import 'package:flutter/material.dart';

class ProfileDetailsScreen extends StatelessWidget {
  final String name;

  const ProfileDetailsScreen({super.key, required this.name});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('$name\'s Profile')),
      body: Center(
        child: Text('Welcome to $name\'s profile!',
            style: const TextStyle(fontSize: 22)),
      ),
    );
  }
}
```

---

## **8️⃣ Assignment: Restaurant Menu Navigator**  

### **Task:**  
- Create a **restaurant app** with two screens:  
  1. **Menu List Screen** – Displays a list of food items.  
  2. **Food Details Screen** – Shows the selected food with an image.  

### **Requirements:**  
- Use **ListView** for menu items.  
- Pass **item name and image** when navigating.  
- Implement **Navigator.push()** and **Navigator.pop()** for navigation.  