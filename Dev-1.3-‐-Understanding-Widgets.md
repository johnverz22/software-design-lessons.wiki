## **1. Understanding Widgets**

In Flutter, everything is a **widget**. Widgets are the building blocks of a Flutter app's UI. They describe what the UI should look like given the current configuration and state.

- **Widgets can be:**  
  - Structural (e.g., `Container`, `Row`, `Column`).
  - Visual (e.g., `Text`, `Image`, `Icon`).
  - Interactive (e.g., `Button`, `TextField`).

Think of widgets as LEGO pieces that you combine to create your app's UI.

---

## **2. Stateless vs. Stateful Widgets**

### **Stateless Widgets**
- **Definition:** A widget that does not change over time. Once built, it cannot be updated.
- **Use Case:** Use stateless widgets for parts of the UI that are static and do not depend on user interaction or data changes.
- **Example:** A `Text` widget displaying a fixed message.

```dart
class MyStatelessWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Text('Hello, Flutter!');
  }
}
```

### **Stateful Widgets**
- **Definition:** A widget that can change over time. It maintains a state that can be updated dynamically.
- **Use Case:** Use stateful widgets for parts of the UI that need to respond to user input or data changes.
- **Example:** A counter app where the number increases when a button is pressed.

```dart
class MyStatefulWidget extends StatefulWidget {
  @override
  _MyStatefulWidgetState createState() => _MyStatefulWidgetState();
}

class _MyStatefulWidgetState extends State<MyStatefulWidget> {
  int _counter = 0;

  void _incrementCounter() {
    setState(() {
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Counter: $_counter'),
        ElevatedButton(
          onPressed: _incrementCounter,
          child: Text('Increment'),
        ),
      ],
    );
  }
}
```

---

## **3. Common Widgets**

Here are some commonly used widgets in Flutter:

### **Text Widget**
- Displays a string of text.
- Example:
```dart
Text('Hello, Flutter!', style: TextStyle(fontSize: 20));
```

### **Container Widget**
- A box that can contain other widgets. It allows customization of properties like padding, margin, color, and size.
- Example:
```dart
Container(
  padding: EdgeInsets.all(16),
  color: Colors.blue,
  child: Text('Inside a Container'),
);
```

### **Row and Column Widgets**
- **Row:** Arranges widgets horizontally.
- **Column:** Arranges widgets vertically.
- Example:
```dart
Row(
  children: [
    Text('Left'),
    Text('Right'),
  ],
);

Column(
  children: [
    Text('Top'),
    Text('Bottom'),
  ],
);
```

### **ListView Widget**
- Displays a scrollable list of widgets.
- Example:
```dart
ListView(
  children: [
    ListTile(title: Text('Item 1')),
    ListTile(title: Text('Item 2')),
    ListTile(title: Text('Item 3')),
  ],
);
```

---

## **4. Building Basic UIs to Display Static Data**

Let’s create a simple UI to display static data using the widgets we’ve learned.

### Example: Profile Card
```dart
class ProfileCard extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(
      padding: EdgeInsets.all(16),
      color: Colors.grey[200],
      child: Column(
        children: [
          CircleAvatar(
            radius: 50,
            backgroundImage: AssetImage('assets/profile_picture.jpg'),
          ),
          SizedBox(height: 16), // Adds space between widgets
          Text('John Doe', style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold)),
          SizedBox(height: 8),
          Text('Software Developer', style: TextStyle(fontSize: 16, color: Colors.grey)),
          SizedBox(height: 16),
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceEvenly,
            children: [
              Icon(Icons.email),
              Icon(Icons.phone),
              Icon(Icons.location_on),
            ],
          ),
        ],
      ),
    );
  }
}
```

### Steps to Build:
1. Use a `Container` to create a card-like structure.
2. Add a `CircleAvatar` for the profile picture.
3. Use `Text` widgets to display the name and job title.
4. Use a `Row` to display icons for email, phone, and location.