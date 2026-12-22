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
  <img src="images/demo.gif" alt="A new visitor opens the first lesson, follows the tips, fixes the code and sees the first dot fill in" width="100%">
</p>

## The idea

Most course sites are a wall of cards. It's hard to see where to start, or how one course leads to another.

Skillora draws the courses as a metro map. A line is a course, a dot is a lesson, and the square at the end is a project. You see where you are, what comes next and where two subjects meet. JavaScript crosses Web pages at **Clicks**, and Algorithms at **Sorting**. Pass a shared stop once and it counts on both lines.

## What it does

| | |
|---|---|
| **Lessons you run** | Read a short explanation, change the code, press Run. The page checks your answer and tells you what is missing. |
| **Three courses** | Web pages, JavaScript and Algorithms: 14 lessons and 3 final projects. |
| **Projects** | Every line ends with something you build, with a task list and an editor. You can add your own ideas too. |
| **Accounts** | Free. Your progress is saved online, so you can go on from any device. |
| **Friends** | Add a friend with a code and see each other on the map. |
| **Notes and files** | Write a note during a lesson and find it later, next to its stop. |
| **Light and dark** | Both are designed and checked for contrast. On a phone, the map becomes three lines you scroll down. |

## Screens

<table>
  <tr>
    <td width="50%"><img src="images/home.png" alt="First page with a short explanation and three steps"><br><b>First visit</b>: what it is and how it works</td>
    <td width="50%"><img src="images/lesson.png" alt="The Loops lesson with code and its result"><br><b>Lesson</b>: read, change, run</td>
  </tr>
  <tr>
    <td><img src="images/project.png" alt="A project with tasks, code and a preview"><br><b>Project</b>: tasks beside the code</td>
    <td><img src="images/friends.png" alt="Friends shown at their stops on the map"><br><b>Friends</b>: who is where</td>
  </tr>
  <tr>
    <td><img src="images/dark.png" alt="The course map in dark colours, with the next lesson on top"><br><b>Coming back</b>: your next lesson, in light or dark</td>
    <td align="center"><img src="images/phone.png" alt="The map as a vertical line on a phone" width="46%"><br><b>Phone</b>: scroll down the line</td>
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

- **Learners' code is locked in.** It runs in a sandboxed frame that cannot reach Skillora, its storage, its cookies or the network. An endless loop is stopped after two seconds.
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
