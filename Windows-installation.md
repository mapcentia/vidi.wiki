# Windows installation
Herunder følger en vejledning i at få Vidi op at køre på Windows (testet på Win 7 og Win10)

**Installer Node og Npm:**   
[https://nodejs.org/dist/v6.11.4/node-v6.11.4-x64.msi](https://nodejs.org/dist/v6.11.4/node-v6.11.4-x64.msi)

**Installer Grunt-cli:**  
npm install -g grunt-cli

**Installer Git**  
[https://github.com/git-for-windows/git/releases/download/v2.14.2.windows.1/Git-2.14.2-64-bit.exe](https://github.com/git-for-windows/git/releases/download/v2.14.2.windows.1/Git-2.14.2-64-bit.exe)

**Launch "Git Bash" fra Start (eller hvordan man nu har valgt at bruge Git)**  

**Clone Vidi source til det dir du vil have det i:**  
git clone https://github.com/mapcentia/vidi.git

**Skift til vidi dir:**  
cd vidi

**Installer npm moduler:**  
npm install

**Kopier standard config'en til en ny config fil:**  
cp config/config.dist.js config/config.js

**Editer config/config.js og ret "WHAT_BACKEND" til "gc2" på linje 13**  

**Transpile kode og templates:**  
grunt hogan browserify

**Start app'en:**  
node .

**I en browser gå til:**  
http://127.0.0.1:3000/app/mydb/public