BUILD PROCEDURE

# Enter WSL Linux as per normal
# Edit the files that you want/need to change in vscode

# Within the WSL Ubuntu Terminal, Run these commands

cd ~/projects/AI_Work/NextJS
source ~/.nvm/nvm.sh
nvm use 22
command -v node
command -v nvm
node -p 'process.platform'
npm config get script-shell

# Both executable paths should start with /home/paul/.nvm/, the platform should be linux, and  script-shell should normally print null. If it prints cmd.exe or a Windows path, check whether an environment variable or npm config is setting it:

env | rg -i '^npm_config_script_shell='
npm config list

# If the environment variable is set, clear it for the current shell with unset npm_config_script_shell NPM_CONFIG_SCRIPT_SHELL. If npm config list shows script-shell in an .npmrc file, remove that setting from the file it identifies.

# Then start the frontend using the same workspace command that worked for you before:

npm run dev --workspace frontend

# If startup instead reports missing dependencies or a native module error, run npm ci from the repository root in WSL, then retry.

# Once the changes have been validated, then move the souce files to git.

git status
git commit -m "Change Description"
git push origin <current branch>

# Now move to the AWS server

cmd
Linux
cd /var/www/carc-app

# get the changes, stashing the existing code

git stash push -m "Lightsail PayPal page before newpp update" -- frontend/src/app/paypal-dues/page.ls
git pull -ff-only origin <current branch>
git log -1 --oneline

# now build the production version

cd frontend
npm run build

# deploy the build to the web

sudo systemctl restart carc-app@prod

# revalidate that the desired changes take place