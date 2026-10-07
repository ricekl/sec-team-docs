git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:ricekl/labbmiljo.git
git push -u origin main

git switch main
git pull origin main
git merge your-branch-name
git push origin main
