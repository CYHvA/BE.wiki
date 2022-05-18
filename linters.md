# Linters

## What linters did you research and why did you chose a specific linter to install into your project?
I researched ESLint, EJS Lint and Markdownlint, I chose these 3 linters because these languages will be used the most in this project. 

### ESLint
ESLint is the standard linter for JavaScript, it find problems and quickly analyze the code. It also has the ability to fix the most common problems it detects automatically. Customizability is also a feature ESLint offers. 

### EJS Lint
EJS Lint is a linter for the template engine EJS. This is simply a program to find errors in EJS. It parses tags like
```ejs
<%
```
```ejs
%>
```
```ejs
<%_
```
```ejs
_&>
```
```ejs
-%>
```
and expression tags like
```ejs
<%=
```
```ejs
<%-
```

### Markdownlint

Markdownlint is a simple tool to write documents like these. It will simply show which errors there are for the Markdown language. 

## What formatters did you research and why did you chose a specific linter to install into your project?
I researched Prettier and Beautify. I personally chose Prettier because of the automation by just simply saving the file and also the amount of users it has. 

### Prettier
Prettier is a formatter that is used by a lot of companies and setting the standard for programmers. It gives the freedom to users to customize the way the user likes in comparison with Beautify. But the best part of Prettier is the ability to automate the formatter by just saving the changes. 

### Beautify
Beautify is a simple formatter that is used internally by VS Code. It lacks the ability to modify the style the users wish to use. This formatter is also automated but is only automated when the setting is properly set. This can be confusing for new users. 

## How are your linters and formatters being used? Through NPM run script? With an extension in your code editor?
I use linters through the terminal but also within VS Code. The formatters I use is fully on VS Code.

## How did you configure the linters and what rules are you using?
I didn't change anything, I don't have any experience with linter or formatters so I don't know what I personally want at the moment.