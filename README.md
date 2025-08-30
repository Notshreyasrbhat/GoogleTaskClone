# ✅ GetItDoneApp

GetItDoneApp is a **concise and intuitive to-do/task management Android app** built with **Kotlin**.  
It helps users organize tasks, set deadlines, prioritize efficiently, and ultimately boost productivity.  

This app is designed with **simplicity and usability** in mind, making task management seamless for everyday users.  

---

## ✨ Features

- ➕ **Create, view, edit, and delete tasks** with ease  
- 🗂️ **Organize tasks** by categories or tags  
- ⭐ **Prioritize important tasks** by starring them  
- 🌙 **Dark mode support** for comfortable use at night  
- 📅 **Due dates and reminders** (planned for extension)  
- 🔍 **Quick search and filter** to find tasks faster  
- 🎨 **Clean Material Design UI** using Google’s Material Components  

---

## 📸 Screenshots

<table>
  <tr>
    <th>Homescreen</th>
    <th>Darkmode</th>
    <th>Starred Tasks</th>
  </tr>
  <tr>
    <td><img src="screenshots/homescreen.png" width="250"></td>
    <td><img src="screenshots/darkmode.png" width="250"></td>
    <td><img src="screenshots/starred.png" width="250"></td>
  </tr>
</table>

---

## 🏗️ Installation & Setup

1. **Clone the repository**  
   ```bash
   git clone https://github.com/Notshreyasrbhat/GetItDoneApp.git
   cd GetItDoneApp

2. **Open in Android Studio**

   * Go to **File → Open**, then select the project folder.

3. **Build & Run**

   * Let **Gradle** sync all dependencies.
   * Connect an Android device with USB debugging enabled, or use an emulator.
   * Click **Run ▶** to install and launch the app.

---

## 📂 Project Structure

```
/.idea/                 – IDE settings (not required in repo)
/app/                   – Main Android app module
  ├── src/
      ├── main/
          ├── java/     – Kotlin source code (Activities, Repositories, ViewModels, etc.)
          ├── res/      – Layout XMLs, drawables, strings, themes
          └── AndroidManifest.xml
  └── build.gradle.kts  – App-level Gradle config
build.gradle.kts        – Root-level Gradle config
settings.gradle.kts     – Gradle settings
gradle.properties       – Gradle project properties
gradlew, gradlew.bat    – Gradle wrapper scripts
gradle/                 – Gradle wrapper files
```

---

## 📦 Dependencies

| Library / Framework           | Purpose                                  |
| ----------------------------- | ---------------------------------------- |
| **AndroidX Core & AppCompat** | Core Android features & backward support |
| **Material Components**       | Material Design UI widgets               |
| **Room / SQLite**             | Local data persistence for tasks         |
| **Kotlin Coroutines**         | Asynchronous task execution              |
| **ViewBinding**               | Type-safe view binding for layouts       |
| **Lifecycle & LiveData**      | Reactive UI updates with ViewModel layer |

---

## 📖 Usage Guide

1. Launch the app.
2. Tap **➕ Add Task** to create a new task.
3. Enter details such as **title, due date, category, tags, or star priority**.
4. Save → Task appears in the home screen list.
5. Tap a task to **edit, mark complete, or delete**.
6. Use **dark mode** for a cleaner look during low light conditions.

---

## 🔮 Roadmap / Future Enhancements

* ⏰ **Push notifications & reminders** for due tasks
* ☁️ **Cloud sync** with Google Drive or Firebase
* 👥 **Collaborative task lists** (share with friends/team)
* 📊 **Analytics dashboard** (task completion rate, streaks, productivity insights)
* 🖼️ **Custom themes** and improved personalization

---

## 🤝 Contributing

Contributions are always welcome!

* Open an **issue** for bugs, improvements, or feature requests.
* Submit **pull requests** with clean, well-documented code.
* Please follow proper Kotlin/Android best practices and maintain code quality.

---

## 🙏 Acknowledgments

* Inspired by **GTD (Getting Things Done)** methodology by David Allen.
* Built with ❤️ using **Kotlin** and **Android Jetpack libraries**.
* Special thanks to the open-source Android community.

---

## 📜 License

This project is licensed under the **MIT License** – you’re free to use, modify, and distribute it.
See the full license in the ![LICENSE](license.txt) file.

---

## 📬 Contact

For support, feedback, or collaborations:

👤 **Shreyas R Bhat**
🔗 [GitHub Profile](https://github.com/Notshreyasrbhat)
