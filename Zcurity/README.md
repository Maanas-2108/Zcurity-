# Zcurity

Zcurity is a beginner-friendly password generator created as a cybersecurity awareness project.

## Problem statement
Users often create weak and predictable passwords, which can make their online accounts more vulnerable to unauthorized access.

## Proposed solution
Zcurity generates random passwords in the user's browser. Users can choose the password length and whether to include uppercase letters, lowercase letters, numbers, and symbols.

## Features
- Adjustable password length (8–32 characters)
- Optional uppercase, lowercase, number, and symbol character groups
- Random password generation using the browser Crypto API
- Simple password-strength estimate
- Copy-to-clipboard button
- Responsive layout for desktop and mobile screens
- Generated passwords are not stored by the application or sent to a server

## Technology stack
- HTML: page structure
- CSS: styling and responsive layout
- JavaScript: application logic
- Web Crypto API: cryptographically secure random values
- Clipboard API: copy generated password

## How to run
1. Download or clone this repository.
2. Open `index.html` in a modern browser such as Google Chrome.
3. Select the password length and character types.
4. Click **Generate password**.
5. Click **Copy** to copy the result.

## Security and limitations
The application uses `crypto.getRandomValues()` for random selection. The strength label is a basic educational estimate based on length and character variety; it is not a full password audit and does not check whether a password has appeared in a data breach. The application does not store passwords. Use a unique password for every account.

## Future scope
- Add an option to exclude confusing characters.
- Add a passphrase generator.
- Improve the strength estimator.
- Add accessibility and localization improvements.
- Package the tool as a browser extension.

## Project screenshots
Screenshots are uploaded in the screenshots folder
1. HOMEPAGE.png- shows the home page of the webpage which loads at startup
2. RANDOMPASS.png- Shows the webpage when the password is randomly generated
3.CUSTOMPASS.png- Shows the webpage when the password is generated with custom settings 