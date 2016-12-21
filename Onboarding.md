#### Requirements:  
`node: 6.9.1`  
`npm: 3.10.8`

#### Steps  
1. Prerequisites global installs: **git, mongo, node, karma protractor, angular-cli, typescript** 
1. Preferred Editor: [Sublime 3](https://www.sublimetext.com/3), install some of these [plugins](https://www.sitepoint.com/essential-sublime-text-javascript-plugins/) to set it up for javascript projects
1. `npm install -g nodemon karma protractor angular-cli typescript`
1. Clone or download using git: `git clone https://github.com/gitwrecked/carDashAng2CliV2.git`
1. Install node dependencies using node package manager: `npm install`
1. Open two terminals
1. On terminal 1, run `node server/server`
1. On terminal 2, run `ng build --watch`
1. Start mongo DB if it is not already running
1. Seed database if empty: `npm run-script seed-db`
1. To run unit tests, execute `ng test` on a separate terminal
1. View in browser at http://localhost:3001

#### Troubleshooting
