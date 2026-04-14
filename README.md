# Task 02 - Branching Workflow

Ostad-Assignment02-Task02

Step 1: Setup Repository

Go to your project:

mkdir Ostad-Assignment02-Task02

cd Ostad-Assignment02-Task02

git init

Create README + first commit:

echo "# Task 02 - Branching Workflow" > README.md

git add .

git commit -m "Initial commit"

git branch -M main

Connect repo:

git remote add origin https://github.com/shajedultonmoy/Ostad-Assignment02-Task02.git

git push -u origin main

 Step 2: Create develop Branch

git checkout -b develop

git push -u origin develop


 Step 3: Create Feature Branches

git checkout develop

git checkout -b feature/payment

Add work:

echo "Payment system started" > payment.txt
git add .
git commit -m "feat: add payment feature"
git push -u origin feature/payment

Create feature/profile

git checkout develop
git checkout -b feature/profile

Add work:

echo "Profile system started" > profile.txt
git add .
git commit -m "feat: add profile feature"
git push -u origin feature/profile

Step 4: Create Bugfix Branch

git checkout develop
git checkout -b bugfix/login-error

Add fix:

echo "Fix login error" > bugfix.txt
git add .
git commit -m "fix: resolve login error"
git push -u origin bugfix/login-error

Step 5: Perform MERGE Strategy

git checkout develop
git merge feature/payment

Push:

git push origin develop

Step 6: Perform REBASE Strategy

git checkout feature/profile
git rebase develop

Then merge:

git checkout develop
git merge feature/profile
git push origin develop
