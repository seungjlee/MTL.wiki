git svn clone https://svn.code.sf.net/p/mathtemplatelibrary/svn MTL
cd MTL
git remote add origin git@github.com:seungjlee/MTL.git
git push -f origin master (If updating existing repository, git push --set-upstream origin master)

To push changes from svn to git:

git svn rebase --add-author-from
git push

To push changes from git to svn:

git pull --rebase
git svn dcommit