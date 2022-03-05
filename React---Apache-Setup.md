## test server setup

install npm
`sudo apt install npm -y`

install create-react-app
`sudo npm install create-react-app`

ubuntu repo installs old nodejs version (10) so you have to curl install

`curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -`
`sudo apt install -y nodejs`

install npm packages for react in source folder (on test server na-main-test/src)
`sudo npm install react-bootstrap bootstrap@5.1.3 react-icons react-router-dom --save`

verify install
if in src folder
`cat ../package.json`

run a production build of your app
`sudo npm run build`

Add the build folder (in the parent folder of the src/ folder) to the document root for your sites-available.conf in vhost

restart apache2
`sudo systemctl restart apache2.service`


