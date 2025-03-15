<html>
<body>
<!--StartFragment--><html><head></head><body>
<p>Navigation in Flutter allows users to move between screens (pages). This is essential in mobile apps to switch between different views, such as a home screen, settings page, or profile page.</p>
<hr>
<h2><strong>1️⃣ What is Screen Navigation?</strong></h2>
<h3><strong>Definition</strong></h3>
<p>Screen navigation is the process of moving between different pages (screens) in an app. In Flutter, each screen is represented as a <strong>widget</strong> (usually a <code inline="">StatelessWidget</code> or <code inline="">StatefulWidget</code>).</p>
<h3><strong>Why is it Important?</strong></h3>
<ul>
<li>Organizes the app into different sections.</li>
<li>Improves user experience by allowing seamless movement between screens.</li>
<li>Enables passing data between different pages.</li>
</ul>
<h3><strong>How Navigation Works in Flutter</strong></h3>
<p>Flutter uses a <strong>stack-based navigation system</strong> where each new screen is placed on top of a stack. When a screen is opened, it's "pushed" onto the stack. When a screen is closed, it's "popped" off the stack.</p>
<hr>
<h2><strong>2️⃣ Types of Navigation in Flutter</strong></h2>
<p>Flutter provides multiple ways to navigate between screens:</p>

Navigation Type | Description
-- | --
Push Navigation | Opens a new screen on top of the current one.
Pop Navigation | Closes the current screen and returns to the previous one.
Named Routes | Uses predefined names to navigate between screens.
Navigation with Arguments | Sends data from one screen to another.


<hr>
<h2><strong>3️⃣ Implementing Basic Navigation</strong></h2>
<h3><strong>Step 1: Setting Up Navigation in <code inline="">main.dart</code></strong></h3>
<p>The <code inline="">MaterialApp</code> widget manages navigation and sets the <strong>home screen</strong>.</p>
<pre><code class="language-dart">import 'package:flutter/material.dart';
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
</code></pre>
<ul>
<li><strong>MaterialApp</strong>: The root widget that manages the navigation stack.</li>
<li><strong>home</strong>: Defines the first screen of the app.</li>
</ul>
<hr>
<h3><strong>Step 2: Create a Home Screen with a Button to Navigate</strong></h3>
<pre><code class="language-dart">import 'package:flutter/material.dart';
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
              MaterialPageRoute(builder: (context) =&gt; const DetailsScreen()),
            );
          },
          child: const Text('Go to Details Screen'),
        ),
      ),
    );
  }
}
</code></pre>
<ul>
<li><strong><code inline="">Navigator.push()</code></strong> adds a new screen on top of the stack.</li>
<li><strong><code inline="">MaterialPageRoute()</code></strong> defines the transition between screens.</li>
</ul>
<hr>
<h3><strong>Step 3: Create a Details Screen with a "Back" Button</strong></h3>
<pre><code class="language-dart">import 'package:flutter/material.dart';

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
</code></pre>
<ul>
<li><strong><code inline="">Navigator.pop(context)</code></strong> removes the current screen and returns to the previous one.</li>
</ul>
<hr>
<h2><strong>4️⃣ Using Named Routes (Recommended for Larger Apps)</strong></h2>
<p>In large apps, manually specifying screens in every navigation call can be difficult. Instead, we can use <strong>named routes</strong>.</p>
<h3><strong>Step 1: Define Named Routes in <code inline="">main.dart</code></strong></h3>
<pre><code class="language-dart">import 'package:flutter/material.dart';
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
        '/': (context) =&gt; const HomeScreen(),
        '/details': (context) =&gt; const DetailsScreen(),
      },
    );
  }
}
</code></pre>
<ul>
<li><strong><code inline="">initialRoute</code></strong>: Sets the first screen when the app starts.</li>
<li><strong><code inline="">routes</code></strong>: Defines a list of named routes for navigation.</li>
</ul>
<h3><strong>Step 2: Navigate Using Named Routes</strong></h3>
<p>Instead of using <code inline="">MaterialPageRoute</code>, update <code inline="">HomeScreen</code> to:</p>
<pre><code class="language-dart">Navigator.pushNamed(context, '/details');
</code></pre>
<hr>
<h2><strong>5️⃣ Passing Data Between Screens</strong></h2>
<p>Apps often need to send data between screens, like passing a user’s name from one page to another.</p>
<h3><strong>Step 1: Modify the Navigation Call</strong></h3>
<pre><code class="language-dart">Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) =&gt; DetailsScreen(data: 'Hello from Home!'),
  ),
);
</code></pre>
<h3><strong>Step 2: Receive Data in the New Screen</strong></h3>
<pre><code class="language-dart">import 'package:flutter/material.dart';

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
</code></pre>
<ul>
<li><strong>Constructor Parameters</strong> allow receiving data when a screen is opened.</li>
</ul>
<hr>
<h2><strong>6️⃣ Practical Project: Simple Profile Navigator App</strong></h2>
<h3><strong>Objective:</strong></h3>
<p>Create an app with two screens:</p>
<ol>
<li><strong>Profile List Screen</strong> – Displays a list of names.</li>
<li><strong>Profile Details Screen</strong> – Displays details of the selected profile.</li>
</ol>
<h3><strong>Project Structure:</strong></h3>
<pre><code>/lib
 ├── main.dart
 ├── screens/
 │    ├── profile_list_screen.dart
 │    ├── profile_details_screen.dart
</code></pre>
<hr>
<h3><strong>Step 1: Create <code inline="">ProfileListScreen</code></strong></h3>
<pre><code class="language-dart">import 'package:flutter/material.dart';
import 'profile_details_screen.dart';

class ProfileListScreen extends StatelessWidget {
  const ProfileListScreen({super.key});

  final List&lt;String&gt; profiles = const ['Alice', 'Bob', 'Charlie'];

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
                  builder: (context) =&gt;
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
</code></pre>
<hr>
<h3><strong>Step 2: Create <code inline="">ProfileDetailsScreen</code></strong></h3>
<pre><code class="language-dart">import 'package:flutter/material.dart';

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
</code></pre>
<hr>
<h2><strong>7️⃣ Assignment: Restaurant Menu Navigator</strong></h2>
<h3><strong>Task:</strong></h3>
<ul>
<li>Build an app with two screens:
<ol>
<li><strong>Menu List Screen</strong> – Displays a list of food items.</li>
<li><strong>Food Details Screen</strong> – Shows the selected item with an image and description.</li>
</ol>
</li>
</ul>
<h3><strong>Requirements:</strong></h3>
<ul>
<li>Use <strong>ListView</strong> to display menu items.</li>
<li>Pass <strong>item name and image</strong> when navigating to the details screen.</li>
<li>Use <strong>Navigator.push()</strong> and <strong>Navigator.pop()</strong> for navigation.</li>
</ul>
<hr>
<h2><strong>8️⃣ Key Takeaways</strong></h2>
<p>✔ <strong>Navigator.push()</strong> – Opens a new screen.<br>
✔ <strong>Navigator.pop()</strong> – Closes the current screen.<br>
✔ <strong>Named Routes</strong> – Makes navigation scalable.<br>
✔ <strong>Passing Data</strong> – Helps send information between screens.</p>
</body></html><!--EndFragment-->
</body>
</html>