# 🚀 Getting Started

Follow these steps to get the game running in your local environment.

## Prerequisites
* A Java IDE (VS Code, IntelliJ, Eclipse, etc.)
* Git

## 🔧 How to Run

1.  **Clone the repository:**
    ```bash
    git clone [Your-Repo-URL]
    ```
2.  **Open in your favorite Java IDE.**
3.  **Configure the Classpath (Critical Step!):**
    This is the most common source of issues. You **must** ensure both the `src` and `res` folders are marked as "Source Roots" (or "Sources") in your IDE's project settings. This tells the Java compiler where to find both your `.java` files and your resource files (images, sounds, maps).
4.  **Locate and run `Game.java`:**
    The main entry point is `src/com/buglife/main/Game.java`.
5.  **Survive.**