# LinkedIn post — 0-shell (ready to copy-paste)

Attach the 3 images in order: 0-shell-post-1.png, 0-shell-post-2.png, 0-shell-post-3.png
Before posting: replace [tag your teammate] with your teammate's LinkedIn tag, and tag Zone01 Oujda.

---

What actually happens behind the commands we type in a terminal every day?

As part of my learning journey at Zone01 Oujda, I explored that question by building 0-Shell — a minimalist Unix-like shell written from scratch in Rust, alongside my teammate [tag your teammate].

No bash. No sh. No external binaries. Every command is implemented by hand, using only the Rust standard library — zero dependencies.

The shell includes 10 built-in commands: echo, cd, ls, pwd, cat, cp, mv, rm, mkdir and exit.

Some of the key technical aspects I worked on:

• Building a custom command parser with single/double quotes, backticks, escape characters, comments and multi-line input
• Implementing a real `ls -l`: Unix permissions (including setuid, setgid and sticky bit), owner and group, file sizes, modification dates and symbolic links — plus `-a` and `-F`
• Working directly with the file system: paths, `~` and `$HOME` expansion, `cd -`, recursive `rm -r` with safety protections
• Structured error handling: clear messages to stderr and back to the prompt, instead of crashing
• A modular architecture: a separate parser and one Rust module per command

Beyond the commands themselves, this project deepened my understanding of systems programming, Rust's ownership and borrowing model, and how a shell interacts with the operating system.

A valuable experience that took me beyond web applications — and made me a better developer overall.

🔗 GitHub: https://github.com/yassinoli/0-shell

#Rust #SystemsProgramming #Unix #Linux #SoftwareDevelopment #Zone01Oujda
