### **Key Concepts**  
1. **StatefulWidgets**  
   - Unlike `StatelessWidget`, `StatefulWidget` can change its UI **dynamically**.  
   - Uses `setState()` to update the UI when a value changes.  

2. **setState()**  
   - Triggers a **UI rebuild** when data changes.  
   - Used inside `StatefulWidget` to modify variables that affect the UI.  

3. **Random Numbers**  
   - The `dart:math` library generates random values.  
   - Useful for creating unpredictable outcomes like a **dice roll** or **coin flip**.  

---

## **Demo Project: Dice Roller App**  

### **Expected Features**  
✅ Displays a **dice image** (1–6).  
✅ Changes **randomly** when a button is clicked.  
✅ Uses `setState()` to update the UI.  

---

### **Project Code**  

```dart
import 'dart:math';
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
      home: DiceRoller(),
    );
  }
}

class DiceRoller extends StatefulWidget {
  const DiceRoller({super.key});

  @override
  _DiceRollerState createState() => _DiceRollerState();
}

class _DiceRollerState extends State<DiceRoller> {
  int diceNumber = 1; // Initial dice face

  void rollDice() {
    setState(() {
      diceNumber = Random().nextInt(6) + 1; // Random number between 1 and 6
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.blueGrey[100],
      appBar: AppBar(title: const Text("Dice Roller")),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Image.asset('assets/dice$diceNumber.png', width: 150),
            const SizedBox(height: 20),
            ElevatedButton(
              onPressed: rollDice,
              child: const Text("Roll Dice"),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

### **Code Breakdown**  
- **StatefulWidget** → Allows the UI to change dynamically.  
- **_DiceRollerState** → Stores `diceNumber`, the state that updates on each roll.  
- **Random().nextInt(6) + 1** → Generates a number **between 1 and 6**.  
- **setState()** → Updates `diceNumber` when the button is clicked.  
- **Image.asset()** → Loads a dice image based on `diceNumber`.  

### **Additional Guide**
You can follow this tutorial: [Flutter Tutorial for Beginners #16 - Stateful Widgets](https://www.youtube.com/watch?v=p5dkB3Mrxdo)

---

## **Activity Project: Coin Flip App**  

### **Task for Students**  
✅ Create a **Coin Flip App** with:  
- A **coin image** (heads/tails).  
- A **button** to flip the coin.  
- Uses **random number logic** (0 = Heads, 1 = Tails).  
- Uses `setState()` to update the coin side.  

### **Hints & Instructions**  
1. Use `StatefulWidget` and `setState()`.  
2. Store an `int` variable (`coinSide`) that updates when flipped.  
3. Use `Random().nextInt(2)` to generate **0 (Heads) or 1 (Tails)**.  
4. Show **Image.asset('assets/heads.png')** or **Image.asset('assets/tails.png')**.  
5. Add a button to trigger `setState()`.  
