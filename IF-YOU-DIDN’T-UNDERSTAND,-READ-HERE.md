# Orgena-Web

Orgena-Web is an interactive, browser-based playground for the Orgena programming language—a simple, English-like scripting language. Write Orgena code, run it instantly, and even create or manipulate real HTML elements and handle events, all in your browser.

[Live Demo](https://hpd666.github.io/Orgena-Web/)  
[Source Code](https://github.com/HPD666/Orgena-Web)

---

## Features

- **English-like Syntax:**  
  Write code in plain, readable statements.

- **Instant Execution:**  
  Type and run Orgena code right in your browser.

- **HTML & DOM Manipulation:**  
  Create, style, and control HTML elements and respond to events.

- **Variables, Arrays, Loops, Functions:**  
  Store and process data with familiar constructs.

- **Open Source:**  
  MIT Licensed and easy to extend.

---

## Getting Started

1. **Clone or Download**
   ```bash
   git clone https://github.com/HPD666/Orgena-Web.git
Open index.html in Your Browser
Or try the [Live Demo](https://hpd666.github.io/Orgena-Web/).
Orgena Code Examples

Hello World

orgena
Say "Hello, Orgena!"
Variables and Conditionals

orgena
x is 7
If x is greater than 5, Say "Big number!" else Say "Small number!"
Loops

orgena
counter is 1
Repeat while counter is less than 6,
  Say counter
  counter is counter plus 1
end
Arrays

orgena
Add "apple" to fruits
Add "banana" to fruits
Add "cherry" to fruits
Show fruits
Count fruits
Functions

orgena
Define greet with name,
  Say "Hello, " plus name plus "!"
end

Call greet with "Orgena"
Create and Handle a Button (DOM Example)

orgena
Create Element button as myBtn
Set text of myBtn to "Say Hello!"
Add myBtn to page
On click of myBtn, run
  Say "Hello from Orgena and HTML!"
end
More DOM and Style

orgena
Create Element div as box
Set text of box to "I'm a colored box!"
Set style of box to "background: #97c1ff; color: #222; padding: 10px; margin: 10px; border-radius: 8px;"
Add box to page
Orgena Language Reference

Basic Statements

Say <expr> — Output text.
<var> is <expr> — Assign a value to a variable.
If <condition>, <statement> else <statement>
Repeat while <condition>, ... end
For each <item> in <list>, ... end
Define <function> with <params>, ... end
Call <function> with <args>
HTML/DOM Extensions

Create Element <tag> as <name>
Set text of <name> to <value>
Set style of <name> to <css>
Add <name> to page
Remove <name> from page
Show <name>
Hide <name>
On click of <name>, run ... end
How It Works

Orgena-Web interprets your code in JavaScript, allowing you to manipulate variables, perform logic, and interact directly with the webpage via custom Orgena commands. The language is Turing complete and extensible.

Contributing

Pull requests and suggestions are welcome!
Feel free to fork, modify, or extend the language.

License

MIT

Credits

Created and maintained by [@HPD666](https://github.com/HPD666).

Try out Orgena-Web, and start building logic and UI in plain English!