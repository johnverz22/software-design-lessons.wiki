### **Key Concepts**  
1. **Layouts**:  
   - `Row`: Places widgets **horizontally**.  
   - `Column`: Places widgets **vertically**.  
   - `Stack`: Overlays widgets on top of each other.  

2. **Text Styling**:  
   - `TextStyle` lets you customize **font size, color, weight, and alignment**.  

3. **Images**:  
   - Use `Image.asset()` for local images.  
   - Use `Image.network()` for online images.  

4. **Buttons**:  
   - `ElevatedButton` creates a clickable button.  
   - `onPressed` defines what happens when clicked.  

---

## **Demo Project: Profile Card App**  
### **Expected Features**  
- Displays a **profile picture**.  
- Shows a **name and job title**.  
- Includes a **Follow button** that prints a message when clicked.  

### **Project Code**  

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: ProfileCard(),
    );
  }
}

class ProfileCard extends StatelessWidget {
  const ProfileCard({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.blueGrey[100],
      body: Center(
        child: Card(
          elevation: 4,
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(10),
          ),
          child: Padding(
            padding: const EdgeInsets.all(20.0),
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: [
                // Profile Image
                CircleAvatar(
                  radius: 50,
                  backgroundImage: AssetImage('assets/profile.jpg'),
                ),
                const SizedBox(height: 10),
                // Name
                Text(
                  "John Doe",
                  style: TextStyle(
                    fontSize: 24,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                // Job Title
                Text(
                  "Flutter Developer",
                  style: TextStyle(
                    fontSize: 18,
                    color: Colors.grey[700],
                  ),
                ),
                const SizedBox(height: 10),
                // Follow Button
                ElevatedButton(
                  onPressed: () {
                    print("Followed John Doe!");
                  },
                  child: Text("Follow"),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```

---

### **Code Breakdown**
- **Scaffold & Center** → Creates a centered layout.  
- **Card** → Adds a **shadowed** box around the profile.  
- **CircleAvatar** → Displays a **round profile image**.  
- **Column** → Arranges elements **vertically**.  
- **Text** → Styles name and job title with `TextStyle`.  
- **ElevatedButton** → Adds a **Follow** button that prints a message when clicked.  

---

## **Activity Project: Business Card App**  

### **Task for Students**  
- **Create a Business Card UI** with:  
  ✅ A **profile image** (use your own or a placeholder).  
  ✅ A **name** and **job title**.  
  ✅ A **contact button** (prints “Contacting [Name]”).  

### **Hints & Instructions**  
1. Start with a **StatelessWidget**.  
2. Use **Column** inside a **Card**.  
3. Apply **TextStyle** to name and title.  
4. Add an **ElevatedButton** with an `onPressed` function.  
5. Use a **CircleAvatar** for the profile image.  
