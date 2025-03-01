### **Key Concepts**  

1. **Using Separate Theme Configuration Files**  
   - Instead of defining the theme in `main.dart`, store theme settings in **separate files** for better organization.  
   - Define **primary colors, text styles, and brightness** centrally.  

2. **User Interaction**  
   - `TextField` captures user input.  
   - `ListView` dynamically displays multiple items.  
   - `setState()` updates the UI dynamically.  

---

## **Project Structure**  

```
/lib
 ├── main.dart
 ├── themes/
 │    ├── light_theme.dart
 │    ├── dark_theme.dart
 ├── screens/
 │    ├── todo_list.dart
 ├── widgets/
 │    ├── task_input.dart
 │    ├── task_list.dart
```

---

## **1️⃣ Defining Separate Theme Files**  

### **light_theme.dart**  
```dart
import 'package:flutter/material.dart';

ThemeData lightTheme = ThemeData(
  brightness: Brightness.light,
  primaryColor: Colors.blue,
  scaffoldBackgroundColor: Colors.white,
  appBarTheme: const AppBarTheme(
    backgroundColor: Colors.blue,
    foregroundColor: Colors.white,
  ),
  textTheme: const TextTheme(
    bodyLarge: TextStyle(color: Colors.black, fontSize: 18),
  ),
);
```

---

### **dark_theme.dart**  
```dart
import 'package:flutter/material.dart';

ThemeData darkTheme = ThemeData(
  brightness: Brightness.dark,
  primaryColor: Colors.blueGrey,
  scaffoldBackgroundColor: Colors.black,
  appBarTheme: const AppBarTheme(
    backgroundColor: Colors.blueGrey,
    foregroundColor: Colors.white,
  ),
  textTheme: const TextTheme(
    bodyLarge: TextStyle(color: Colors.white, fontSize: 18),
  ),
);
```

---

## **2️⃣ Main App with Theme Switching**  

### **main.dart**  
```dart
import 'package:flutter/material.dart';
import 'themes/light_theme.dart';
import 'themes/dark_theme.dart';
import 'screens/todo_list.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatefulWidget {
  const MyApp({super.key});

  @override
  _MyAppState createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  bool isDarkMode = false;

  void toggleTheme() {
    setState(() {
      isDarkMode = !isDarkMode;
    });
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: isDarkMode ? darkTheme : lightTheme,
      home: ToDoList(toggleTheme: toggleTheme),
    );
  }
}
```

---

## **3️⃣ To-Do List Screen**  

### **todo_list.dart**  
```dart
import 'package:flutter/material.dart';
import '../widgets/task_input.dart';
import '../widgets/task_list.dart';

class ToDoList extends StatefulWidget {
  final VoidCallback toggleTheme;

  const ToDoList({super.key, required this.toggleTheme});

  @override
  _ToDoListState createState() => _ToDoListState();
}

class _ToDoListState extends State<ToDoList> {
  final List<String> tasks = [];

  void addTask(String task) {
    if (task.isNotEmpty) {
      setState(() {
        tasks.add(task);
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("To-Do List"),
        actions: [
          IconButton(
            icon: const Icon(Icons.brightness_6),
            onPressed: widget.toggleTheme,
          ),
        ],
      ),
      body: Column(
        children: [
          TaskInput(onSubmit: addTask),
          Expanded(child: TaskList(tasks: tasks)),
        ],
      ),
    );
  }
}
```

---

## **4️⃣ Task Input Widget**  

### **task_input.dart**  
```dart
import 'package:flutter/material.dart';

class TaskInput extends StatefulWidget {
  final Function(String) onSubmit;

  const TaskInput({super.key, required this.onSubmit});

  @override
  _TaskInputState createState() => _TaskInputState();
}

class _TaskInputState extends State<TaskInput> {
  final TextEditingController controller = TextEditingController();

  void submitTask() {
    widget.onSubmit(controller.text);
    controller.clear();
  }

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(16.0),
      child: Row(
        children: [
          Expanded(
            child: TextField(
              controller: controller,
              decoration: const InputDecoration(
                labelText: "Add a task",
                border: OutlineInputBorder(),
              ),
            ),
          ),
          const SizedBox(width: 10),
          ElevatedButton(
            onPressed: submitTask,
            child: const Text("Add"),
          ),
        ],
      ),
    );
  }
}
```

---

## **5️⃣ Task List Widget**  

### **task_list.dart**  
```dart
import 'package:flutter/material.dart';

class TaskList extends StatelessWidget {
  final List<String> tasks;

  const TaskList({super.key, required this.tasks});

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: tasks.length,
      itemBuilder: (context, index) {
        return ListTile(
          title: Text(tasks[index]),
          leading: const Icon(Icons.task),
        );
      },
    );
  }
}
```

---

## **Activity Project: Shopping List App with Theming**  

### **Task for Students**  
✅ Create a **Shopping List App** with:  
- A **TextField** to enter shopping items.  
- A **ListView** to display items.  
- A **Dark Mode toggle** (using a separate `theme/` folder).  

### **Hints & Instructions**  
1. **Copy the same project structure** as the To-Do List.  
2. Replace **"tasks"** with **"shopping items"** in the list.  
3. Change `Icon(Icons.task)` to `Icon(Icons.shopping_cart)`.  
4. Ensure `ThemeData.light()` and `ThemeData.dark()` are in **separate files**.  
