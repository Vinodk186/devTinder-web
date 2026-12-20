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