# Changelog Cheat Sheet

1. Install via npm
    ```shell
    npm i --save-dev standard-version
    ```
2. Add an npm run script to your `package.json`:
    ```json
    {
      "scripts": {
        "release": "standard-version"
      }
    }
    ```
3. First Release
    ```
    npm run release -- --first-release
    ```

Next custom release
```
npm run release -- --release-as 1.1.0
```

Release (1.0.0 --> 1.0.1)
```
npm run release -- --release-as minor
```

Minor release (1.0.0 --> 1.1.0)
```
npm run release -- --release-as minor
```
## Link
- [Github Standard Version](https://github.com/conventional-changelog/standard-version): Libreria
- [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/#specification)
- [Angular Guidelines](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)
- [Conventional Changelog](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional)

## Types

Most frequent:
- `feat`: A new feature
- `fix`: A bug fix
- `perf`: A code change that improves performance
- `refactor`: A code change that neither fixes a bug nor adds a feature
- `style`: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
- `docs`: Documentation only changes

Others:
- `chore`: Changes to the build process or auxiliary tools and libraries such as documentation generation
- `build`: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
- `ci`: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
- `test`: Adding missing tests or correcting existing tests

## Struttura commit

## Commit Message Format
Each commit message consists of a header, a body and a footer. The header has a special format that includes a type, a scope and a subject:
```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```
### Subject
The subject contains a succinct description of the change:

- use the imperative, present tense: "change" not "changed" nor "changes"
- don't capitalize the first letter
- no dot (.) at the end
### Body
Just as in the subject, use the imperative, present tense: "change" not "changed" nor "changes". The body should include the motivation for the change and contrast this with previous behavior.

### Footer
The footer should contain any information about Breaking Changes and is also the place to reference GitHub issues that this commit Closes.

*Breaking Changes* should start with the word `BREAKING CHANGE`: with a space or two newlines. The rest of the commit message is then used for this.

A detailed explanation can be found in this document.

## Altri esempi

### Commit message with description and breaking change footer
```
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

### Commit message with ! to draw attention to breaking change
```
feat!: send an email to the customer when a product is shipped
```
### Commit message with scope and ! to draw attention to breaking change
```
feat(api)!: send an email to the customer when a product is shipped
```
### Commit message with both ! and BREAKING CHANGE footer
```
chore!: drop support for Node 6

BREAKING CHANGE: use JavaScript features not available in Node 6.
```
### Commit message with no body
```
docs: correct spelling of CHANGELOG
```
### Commit message with scope
```
feat(lang): add Polish language
```
