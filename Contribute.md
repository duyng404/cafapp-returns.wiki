# Contribute

This is a guide on how to start contributing. It will covers the basics of setting up and running, and also some basic technical info about the app. The recommended git workflow is at the bottom.

Note that if you have any question about any of these just ask me. Questions are welcome. I know this is a lot to take in all at once.

## The stack

The server is written in Go. It uses MySQL as the database layer. There is no separate frontend framework, we only use basic static html/css with some bootstrap styling.

## Set up local dev environment

#### Install Golang

- Hopefully you all got it installed
- Here are some useful link to read:
  - https://golang.org/doc/install
  - https://golang.org/doc/code.html (read the section *Code Organization*)
- Make sure you understand what GOPATH is, and have it set up properly depending on your environment
- Windows: read [this guide](https://medium.freecodecamp.org/setting-up-go-programming-language-on-windows-f02c8c14e2f)

#### Install MySQL

- You must install and run a local mysql server on your machine, so that the application can hook up and work.
- The version we use is 5.7, however I think this is not important (just choose any version available)
- Linux guide: [here](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-18-04)
- Windows guide: I think [this guide](http://www.mysqltutorial.org/install-mysql/) is accurate. If it's not, you're gonna have to venture out and look on your own
- After installation, get access to a terminal (windows should be able to use cmd i think) and run `mysql -u root`. If your root user has password, use `mysql -u root -p`.
- Run the following command:
```
mysql> CREATE DATABASE cafapp;
mysql> CREATE USER cafapp@localhost IDENTIFIED BY 'cafapp';
mysql> GRANT ALL PRIVILEGES ON cafapp.* TO cafapp@localhost;
mysql> FLUSH PRIVILEGES;
```

If you're not sure whether or not the db was installed correctly, just try to run the app (instructions below) and see if it has any error.

#### Set up the app

- Assuming you got your GOPATH at ~/go/src. `cd` into the src folder.
- Clone: `git clone https://github.com/duyng404/cafapp-returns.git`
- `cd cafapp-returns`
- Set up the config: Check your email, I should have sent you an email with a .go file attached. Download it and put it into the `config` folder, as filename `config.go`.
- run the app: `go run main.go`
- if run success, console should display some ASCII art. Go to localhost:7000 to use the app.

## How to contribute

#### Prerequisite

Some knowledge is required. Most of them come from reading documentations, and the rest are from reading the code to understand what it's doing. Here are a list of the go packages being used:

- gin: ([github link](https://github.com/gin-gonic/gin)) - gin is the web framework. skim through the github and read some code to get a feel.
- gorm: ([github link](https://github.com/jinzhu/gorm) [guide link](http://gorm.io/)) - gorm is the database layer and connect to the mysql server. Should skim through the guide.
- gin middlewares:
  - sessions: used to save data across requests. Look at examples [here](https://github.com/gin-contrib/sessions)
  - authentication: we use jwt for authentication. This has already been implemented so you don't need to worry. But it is useful to dig deep into if you want. They're in the file `gin/middlewares.go` and `jwt/jwt.go`.
  - static: the folder `static` is served, err, statically. Meaning that if you put any files in the `static` folder, you can access it at `localhost:7000/static/path/to/file.here` in the web browser.

#### HTML template

Now the next question you may ask is, where are all the HTML files?

They are in the folder `templates`, but a bit complicated, let me explain.

Each template must have a "base" file. The base file must be directly inside the templates folder (for example, the landing template has one `landing.html` in the `template` folder.

If the template have sub-templates, there must be a folder with the same name as the html file in the templates folder. (for example, `landing` folder for the equivalent `landing.html`)

These sub-templates can be named anything, but it is recommended to start with the base template name.

When rendering the HTML in gin, use the function `renderHTML()`. The function is located in `gin/utils.go`. You give it a status code (usually 200 for StatusOK), a template name, and a data object. The renderer will match the data object with the html file to render it. The data object is a map, so you can put in anything you want. For example, say, you put `data["username"] = "gus the lion"`, and then pass that `data` to `renderHTML()`, in the html you can use `{{ .username }}` and it will replace it with "gus the lion".

For how exactly the templates syntax works, and how to some more complicated templating tricks like `if` and `range`, read *very carefully* the Overview section of this doc https://golang.org/pkg/text/template. This is important and should be read before you do any HTML.

#### Styling

- The project uses bootstrap (https://getbootstrap.com/docs/4.1/) as the css framework
- If you don't know about bootstrap before, you should definitely read the docs and familiarize yourself with it before working on any UI stuff.
- We have some custom bootstrap colors: in addition to primary, secondary, danger, etc... You can also use ca-yellow1, ca-yellow2, ca-yellow3 and ca-yellow4. Like so: `btn btn-ca-yellow1` (button color) `text-ca-yellow2` (text color) `bg-ca-yellow3` (background color)

#### GitHub workflow

- Whenever you want to make changes, create a branch (the branch should be related to an issue. In which case, include the issue number and a short description in the branch name, for example, `3-new-wiki`)
- `git fetch`
- `git checkout new-branch-name-here`
- work on it as normal
- `git commit ...`
- `git push`
- When you're done with a branch, submit a pull request *INTO* staging