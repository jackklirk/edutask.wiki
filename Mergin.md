git checkout -b JulianFrattini-master master
git pull https://github.com/JulianFrattini/edutask.git master
git checkout master

git merge --no-ff JulianFrattini-master
git push origin master
