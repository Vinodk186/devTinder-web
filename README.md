# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.


Our devTinder-web app structure

Body
    Navbar
    Route=/ => Feed
    Route=/login => Login
    Route=/connection => Connections
    Route=/profile => Profile



# Deployment
 - Signup on AWS
 - Launch instance
 - chmod 400 <secret>.pem
 - connect to the machine using following ssh command
 ssh -i "devTinder-secret.pem" ubuntu@ec2-3-108-238-188.ap-south-1.compute.amazonaws.com
 - install fnm(fast node manager), it is the replacement of NVM(node version manager)
 -git clone on EC2 instance
 ## Frontend deployment
    - npm install -> install the dependencies
    - npm run build
    - install NGINX
      - sudo apt update
      - sudo apt install nginx
      - nginx -v
      - sudo systemctl status nginx
      - systemctl is-enabled nginx
    - Copy code from dist(build files) to /var/www/html/
      - ubuntu@ip-172-31-8-25:~/devTinder-web$ sudo scp -r dist/* /var/www/html
    - Enable port :80 of your instance

## Backend deployment
    - allowed ec2 instance public IP on mongodb server
    - install PM2 using -> npm install pm2 -g
    - start pm2 using -> pm2 start npm --name "devtinder-backend" -- start
    - pm2 logs
    - pm2 list, pm2 flush <name>, pm2 stop <name>, pm2 delete <name>
    - config nginx - /etc/nginx/sites-available/default
    - restart nginx - sudo systemctl restart nginx
    - Modify the BASEURL in frontend project to "/api"

# Nginx config:
    Frontend = http://3.108.238.188/
    Backend = http://3.108.238.188/:7777/

    Domain name = devtinder.com => 43.204.96.49

    Frontend = devtinder.com
    Backend = devtinder.com:7777 => devtinder.com/api
  
   ## nginx config file 
      server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name 3.108.238.188;

    root /var/www/html;
    index index.html;

    # React frontend
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Node.js backend
    location /api/ {
        proxy_pass http://localhost:7777/;
        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

## Frontend deployment (React + Vite + Nginx) after pushing some changes
    cd ~/devTinder-web
    git pull
    npm ci
    npm run build
    sudo scp -r dist/* /var/www/html
      - For frontend latest changes deployment- No start, restart or reload is required.
      - Nginx automatically serves the updated production files from /var/www/html.

## Backend deployment (Node.js + PM2) after pushing some changes
    cd ~/devTinder
    git pull
    npm ci
    - You must restart your backend to load the updated code and dependencies.
    pm2 restart devtinder-backend
    pm2 list

## Stop and start the EC2 intance
   # Stop only your frontend and backend
       -If wants to keep EC2 instance running but stop the application, use these commands.
           - Stop the Node.js backend: pm2 stop <name> ---> pm2 stop devtinder-backend
           - Stop Nginx: sudo systemctl stop nginx
        
        - When you want to resume use follwing command:
           - pm2 restart <name> ---> pm2 restart devtinder-backend
           - sudo systemctl start nginx

   # Stop the entire EC2 instance
        - Stopping the EC2 instance automatically stops your frontend, backend, Nginx and PM2 processes.
          Steps
            1. Sign in to the AWS EC2 Console – Mumbai Region.
            2. Go to Instances.
            3. Select your DevTinder instance.
            4. Click Instance state.
            5. Select Stop instance.
            6. Confirm by clicking Stop.
            Wait until the instance state changes from: Running >> Stopping >> Stopped

   # Start EC2 instance
       - Step 1: Start your EC2 instance
           - AWS Console → EC2 → Instances → DevTinder → Instance state → Start instance.

           - Your current public IP is 3.108.238.188.

           - AWS normally assigns a new public IPv4 address after stopping and starting an instance unless you use an Elastic IP. 

           - Use the new IP address to connect through SSH. Also update your Nginx server_name and domain DNS record and also add this new ip in mongodb IP Access List, if applicable.
              - Update Nginx server_name using following command:
                 - Step 1: Connect to EC2 through PowerShell using following command 
                     ssh -i "devTinder-secret.pem" ubuntu@NEW_PUBLIC_IP
                 - Step 2: Open the Nginx configuration file using following command
                     sudo nano /etc/nginx/sites-available/default
                 - Step 3: Replace the old IP address 
                     server_name <public ip>; Replace public with your new public IP address. like below:
                     server_name 3.108.238.188;
                 - Step 4: Save and exit, follow below steps to save and exit
                     - Ctrl + O
                     - Enter
                     - Ctrl + X
                 - Step 5: Validate and reload Nginx
                     - sudo nginx -t
                     - sudo systemctl reload nginx

       - Step2: after started EC2 instance and updated the Nginx server_name and updated new public IP in mongodb IP Access List, follow these steps to start your Node.js backend(PM2) again.

           - Step 1: Go to your backend project
               - cd <backend project folder name>
           - Step 2: Verify your Node.js and PM2 versions
               - node -v
                  - Give node version, if expected node version not showing than need to change the 
                  node version using this command 
                  - fnm use <Exact node version>
               - Then verify PM2: pm2 --version
           - Step 3: Check your PM2 process list: 
               - command: pm2 list
           - Step 4: Start your backend: Depending on the output of "pm2 list" command, follow the   appropriate option.
               - Case 1: If PM2 process list is empty, than use below command: 
                  pm2 start npm --name "devtinder-backend" -- start
               - Case 2: If in PM2 process list Application status is showing stopped, than need to restart the PM2 process using process name, using below command
                  pm2 restart <name>  ---> pm2 restart devtinder-backend
               - Case 3: If in PM2 process list Application status is showing online, than No need to start it again. Verify that the backend is responding.
           - Step 5: Verify backend status using below command: 
                  pm2 list
           - Step 6: Check application logs:
                  pm2 logs devtinder-backend --lines 20 --nostream
       