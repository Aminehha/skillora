<p align="center">
  <img src="images/banner.svg" alt="Skillora: pick a line, learn stop by stop" width="100%">
</p>

<p align="center">
  <b>A free course website for beginners.</b><br>
  You read a little, write code on the page, and it tells you if it is right.
</p>

<p align="center">
  <a href="https://skillora-one-rose.vercel.app"><b>Start learning</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/Aminehha/skillora/issues/new?template=request.yml">Skillora for your school</a>
</p>

<p align="center">
  <img src="images/demo.gif" alt="A visitor writes a web page, a Python program and terminal commands, and sees the dots fill in on the map" width="100%">
</p>

## The idea

Most course sites are a wall of cards. It's hard to see where to start, or how one course leads to another.

Skillora draws the courses as a metro map. A line is a course, a dot is a lesson, and the square at the end is a project. You see where you are, what comes next and where two subjects meet. Style leaves HTML at **Colours**, and Git leaves the command line at **Write**. Pass a shared stop once and it counts on both lines. On the Courses page each course is a ticket that shows how far you are.

## What it does

| | |
|---|---|
| **Lessons you run** | Read a short explanation, type the code yourself, press Run. The page checks your answer and tells you what is missing. |
| **465 lessons on 44 lines** | HTML 48, CSS 52, JavaScript and the browser 77, Algorithms 19, Python 75, Command line 33, Git 30, Security 47, Back end 27, MySQL 59. Each line ends with a project. |
| **Four steps in every lesson** | Copy it, change it, do it alone, then a challenge: 1,860 exercises. Every lesson has a drawing and an example. |
| **Real Python and SQL** | Both run in your browser, numpy and pandas included. Nothing to install. |
| **Watch it run** | See a Python, JavaScript or MySQL program go line by line, with every value and table next to it. |
| **MySQL from zero** | From "what is a database?" to joins, transactions, JSON and search. The exercises of the first four lines are compared with a real MySQL server. |
| **A real back end** | Write servers with Flask, send them requests, and connect them to a database, with sign-in, roles, uploads, tests and Docker. |
| **A computer to practise on** | A terminal with files, pipes, permissions, scripts, services, logs, a firewall and SSH, and a small network with Wi-Fi, a VPN and tools such as nmap and tcpdump. Git has branches, conflicts, pull requests, a colleague who pushes first, and ways to bring lost work back. |
| **Six whole websites** | From a café page to a trip through space. You get the picture and write the code, part by part. |
| **Thirteen big jobs** | A shop database that restocks itself, servers in Python, scripts, a website that is down at 3 in the morning, security tests on your own practice shop, a hacking game with five hidden flags, and an office where somebody is already inside. A hint is always there, and the answer after your first try. |
| **Short problems** | 15 of them, from turning a word around to finding the way out of a maze. Solve them in JavaScript or in Python. |
| **Quizzes** | Three questions after each lesson and an exam for each line. What you got wrong comes back two days later. |
| **Paths** | Front end, Back end, Full stack, Python and data, MySQL, Tools and safety, or Algorithms: every step in the right order. |
| **Look something up** | Search every lesson, or open the cheat sheet of a line. |
| **Three languages** | English, French and Arabic, right to left included. |
| **Accounts** | Free. Your progress is saved online, so you can go on from any device. |
| **Friends** | Add a friend with a code and see each other on the map. |
| **Notes and files** | Write a note during a lesson and find it later, next to its stop. |
| **Light and dark** | Both are designed and checked for contrast. On a phone, the map becomes lines you scroll down. |

## Screens

<table>
  <tr>
    <td width="50%"><img src="images/map.png" alt="The course map with coloured lines and the next lesson on top"><br><b>The map</b>: your next lesson on top</td>
    <td width="50%"><img src="images/python.png" alt="A Python lesson about dictionaries with its result"><br><b>Python</b>: type it, run it</td>
  </tr>
  <tr>
    <td><img src="images/database.png" alt="A MySQL lesson about joins with a table as the answer"><br><b>Databases</b>: ask with SQL, get a table</td>
    <td><img src="images/terminal.png" alt="A merge conflict in the practice terminal, in dark colours"><br><b>Git</b>: solve a real conflict</td>
  </tr>
  <tr>
    <td><img src="images/html.png" alt="An HTML lesson about table headings, with a drawing, three steps and the finished table"><br><b>A lesson</b>: a drawing, three steps and a challenge</td>
    <td><img src="images/job.png" alt="A job in the terminal: the website is down because the disk is full"><br><b>A big job</b>: rescue a server at 3 in the morning</td>
  </tr>
  <tr>
    <td><img src="images/challenge.png" alt="The Sahara Trails website challenge with its picture and parts"><br><b>Challenges</b>: build it from the picture</td>
    <td><img src="images/friends.png" alt="Friends shown at their stops on the map"><br><b>Friends</b>: who is where</td>
  </tr>
</table>

## How it is built

```mermaid
flowchart LR
  App["Skillora<br/>React + TypeScript"] -- "code" --> Runner["Code runner<br/>locked frame"]
  Runner -- "result" --> App
  App --> Guest["Guest<br/>your browser only"]
  App --> Server["Members<br/>Node.js API"]
  Server --> Db["Turso<br/>SQLite online"]
```

- **Learners' code is locked in.** It runs in a sandboxed frame that cannot reach Skillora, its storage, its cookies or the network. An endless loop is stopped after a few seconds.
- **Python and SQL are the real thing.** [Pyodide](https://github.com/pyodide/pyodide) and [sql.js](https://github.com/sql-js/sql.js) run in the same locked frame, and the browser keeps them after the first visit.
- **Every lesson is tested.** A real Chrome tries each one twice: the starting code must get helpful feedback, and the solution must pass.
- **Accounts are protected.** Passwords are hashed with scrypt, sessions use safe cookies, and requests are checked and limited. Tests try to read, change and delete another person's things.
- **The whole journey is tested.** A guest signs up, switches device, adds a friend, forgets the password and deletes the account.
- **Friends see stops only.** Never your code, notes, files or email.

## Guest or member

| | Guest | Free account |
|---|---|---|
| Start | At once, no sign-up | Name, email and password |
| Progress | Stays in your browser | Saved online, on every device |
| Friends | Three examples | Real people, added with a code |

Create an account later and everything you did as a guest comes with you. Skillora sends no email: a recovery code gets you back in if you forget your password. You can delete your account, and everything in it, at any time.

## Skillora for your school

Learning on the site is free. The code isn't here, and there is nothing to download.

If you want your own Skillora, with your courses and your name on it, [send a request](https://github.com/Aminehha/skillora/issues/new?template=request.yml). Requests are public, so please leave out phone numbers and addresses.

---

Skillora started as an exercise based on an Elzero Web School layout. This version has a new design, new code and its own lessons.

Made by [AmineDev](https://github.com/Aminehha). All rights reserved, see [LICENSE](LICENSE).
