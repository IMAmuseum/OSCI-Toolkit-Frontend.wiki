Currently under-development in the "theme" branch
==

The OSCI Toolkit now allows developers to create custom themes for the front end web app. 

To build custom themes or create distribution ready versions of edited existing themes you will need to have Node.js and Grunt installed on your system. Both of which will require running commands from the from your terminal. 

First check if Node.js is already installed or update to the latest version:

```
npm update -g npm
```

If you get the response `command not found` you will need to download the Node.js packaged installer: [https://nodejs.org/download/](https://nodejs.org/download/)

After Node.js is installed you will need to install `grunt` using `npm`:

```
npm install -g grunt-cli
```

Next navigate to the root directory of your `OSCI-Toolkit-Frontend` installation and simply run:

```
npm install
```

This command installs all of the `npm` dependencies for the grunt script defined in the `package.json` file and places them into the `node_modules` directory. 

If you are having trouble running the above commands try prefixing them with `sudo` which will prompt you for your computer admin password.

Now you are ready to run grunt on your theme or and existing theme you are modifying.

``` 
grunt --theme='themeFolderName'
```

By default this command watches your javascript, scss, css and templates for changes and triggers a `livereload` event used by various browser plugins:
[Chrome](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=2&cad=rja&uact=8&sqi=2&ved=0CCgQFjAB&url=https%3A%2F%2Fchrome.google.com%2Fwebstore%2Fdetail%2Flivereload%2Fjnihajbhpnppcggbcgedagnkighmdlei%3Fhl%3Den&ei=VYkIVeq6OsecgwT_7YKADg&usg=AFQjCNE3uLWl-7EsJ9SPxfbqp4JErdhiTQ&sig2=9PYRq4q08oaAUXLol-yEVw) or [Firefox](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CB4QFjAA&url=https%3A%2F%2Faddons.mozilla.org%2Fen-us%2Ffirefox%2Faddon%2Flivereload%2F&ei=HYoIVf-VHsPCggTYi4Ng&usg=AFQjCNGsE_l-orw8MwyGW9mcQ2-y8H2F5Q&sig2=-OVc79aag4OuVP1Mksob6A&bvm=bv.88198703,d.eXY)

To exit `livereload` hit `Ctrl + c`

When you are finished with add `final` to your grunt command:

``` 
grunt --theme='themeFolderName' final
```

This command will create minified / concatenated versions of your front-end theme in the `dist/themes/themeFolderName` directory. 

