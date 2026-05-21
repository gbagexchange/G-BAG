# Initialize git in your project
git init -b main

# Stage and commit all files
git add .
git commit -m "initial commit"

# Link your local folder to your online GitHub repository
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git

# Push your code to GitHub
git push -u origin main -f
