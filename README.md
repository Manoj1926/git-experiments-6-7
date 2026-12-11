git switch -c bugfix-branch
echo "def subtract(a, b): return a - b" >> hello.py
git add hello.py 
git commit -m "Add subtract() function" 
git log --oneline -1 
git switch main
git cherry-pick <commit-hash> 
git log --oneline 
echo "temp change" >> hello.py
git add hello.py 
git commit -m "Temporary commit to demonstrate reset" 
git reset --soft HEAD~1   
git status
git reset --mixed HEAD 
git status
git reset --hard HEAD
git status
echo "faulty change" >> hello.py
git add hello.py
git commit -m "Introduce a faulty change"
git log --oneline -1
git revert HEAD 
git log --oneline --graph 
