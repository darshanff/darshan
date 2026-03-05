# Basic GitHub Project

This is a simple beginner project to upload to GitHub using VS Code.

## Project Structure
- main.py : Simple Python program
- requirements.txt : Project dependencies
- .gitignore : Files Git should ignore

## How to Run
```bash
python main.py
```

## Steps to Upload to GitHub Using VS Code
1. Open this folder in VS Code.
2. Initialize Git:
   ```bash
   git init
   ```
3. Add files:
   ```bash
   git add .
   ```
4. Commit:
   ```bash
   git commit -m "Initial commit"
   ```
5. Create a GitHub repository and connect:
   ```bash
   git remote add origin <your-repo-url>
   git branch -M main
   git push -u origin main
   ```