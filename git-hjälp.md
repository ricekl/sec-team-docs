# Git hjälp

## Skapa repo

git init<br>
git add README.md<br>
git commit -m "first commit"<br>
git branch -M main<br>
git remote add origin git@github.com:USERNAME/REPO.git<br>
git push -u origin main<br>
<br>

## Uppdatera eller lägg till en fil
Uppdatera alltid din branch från main först innan du commitar

git switch branchnamn<br>
git add .<br>
git commit -m "Commitmeddelande"<br>
git push<br>

## Uppdatera main från din branch

git switch main<br>
git pull origin main<br>
git merge branchnamn<br>
git push origin main<br>

## Uppdatera din branch från main


git switch main<br>
git pull<br>
git switch branchnamn<br>
git fetch origin<br>
git merge origin/main<br>
git push origin branchnamn<br>

