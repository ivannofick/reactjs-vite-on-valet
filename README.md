# Reactjs vite using valet
these tutorial use virtual host on mac using valet
###
---
1. Make sure valet is installed on your mac
> Install Valet if you haven’t already, [click](https://github.com/ivannofick/install-laravel-on-mac-m1)


2. Navigate to your project folder
```
cd /path/ke/project-react
```
3. Link it to valet using your custom domain
```
valet link yourdomain
```
> This creates the domain: [ http://yourdomain.test]


> if you prefer .local or whatever instead of .test, change the TLD in valet :
```
valet tld local
```
> Now your domain will be: [ http://yourdomain.local ]

4. Finally, run your React development server and set up a Valet proxy
```
yarn dev --host && valet proxy yourdomain http://127.0.0.1:5173
```
